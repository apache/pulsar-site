---
id: security-post-quantum
title: Post-quantum TLS key exchange
sidebar_label: "Post-quantum TLS"
description: Protect Pulsar TLS connections against harvest-now-decrypt-later attacks by negotiating the hybrid post-quantum key exchange X25519MLKEM768, and verify it per component and client.
---

A sufficiently large quantum computer could break the elliptic-curve key exchange that TLS uses today. An attacker can record encrypted traffic now and decrypt it later ("harvest now, decrypt later"). TLS 1.3 counters this with a **hybrid key exchange** that combines a classical group with a post-quantum one, so a connection stays secure as long as either of the two holds.

Pulsar uses the hybrid group **`X25519MLKEM768`** ([ML-KEM](https://csrc.nist.gov/pubs/fips/203/final) combined with X25519, [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html)). There is no Pulsar-specific switch for it: it is negotiated by the TLS library underneath each component. Getting post-quantum protection therefore means making sure **both ends of every connection run a TLS library that offers `X25519MLKEM768`**, and then verifying it.

:::note

This page covers the key exchange, which protects the confidentiality of data in transit. It does not cover post-quantum certificates and signatures (for example ML-DSA), authentication tokens, or [end-to-end message encryption](security-encryption.md), which still use classical algorithms.

:::

## What you need

- **TLS 1.3.** The hybrid group exists only in TLS 1.3. The default of Pulsar's built-in TLS factory is TLS 1.3 and TLS 1.2; if you set `tlsProtocols`, keep `TLSv1.3` in the list. See [Configure TLS Protocol Version and Cipher](security-tls-transport.md#configure-tls-protocol-version-and-cipher).
- **A TLS library that offers the hybrid group, on both ends.** The library depends on the component and on the engine it uses:

| TLS library | Offers `X25519MLKEM768` |
| --- | --- |
| Netty native engine (BoringSSL from `netty-tcnative-boringssl-static`) | Yes, by default, on any JDK |
| JDK TLS (JSSE) | Only on JDK builds that implement [JEP 527](https://openjdk.org/jeps/527): JDK 27, and backports such as Temurin 25.0.5. JDK 21 does not offer it |
| Conscrypt (the default for the broker's HTTPS listener when available) | Yes |
| OpenSSL | 3.5 or later |
| Go `crypto/tls` | Go 1.24 or later |

If one end does not offer the hybrid group, the connection does not fail: both ends fall back to a classical group such as `X25519`. This keeps rolling upgrades safe, but it also means a missing post-quantum library is **silent**. Always verify, as described in [Verify the negotiated group](#verify-the-negotiated-group).

## Broker and proxy

The broker and the proxy use Netty's native BoringSSL engine for the binary protocol port whenever `netty-tcnative` is available, which is the case in the binary distribution, and they use Conscrypt for the HTTPS listener when it is available. Both negotiate `X25519MLKEM768` out of the box regardless of the JDK (tested with JDK 21), and a client that only supports classical groups keeps working.

To make sure the native engine is used for the binary protocol listener and for outbound broker connections (such as geo-replication over `pulsar+ssl://`), do not select the JDK engine:

```properties
# Leave unset (native engine when available) or set it explicitly.
tlsProvider=OPENSSL
brokerClientTlsProvider=OPENSSL
```

Setting `tlsProvider=JDK`, or setting `jsseProvider` (which selects the JDK engine), makes the listener depend on the JDK's own TLS support. On a JDK without JEP 527 that means classical key exchange only. For the HTTPS listener, `webServiceTlsProvider` and the JVM's default security providers play the same role. See [TLS providers and custom factories](security-tls-transport.md#tls-providers-and-custom-factories).

## Java client

The Java client negotiates `X25519MLKEM768` by default regardless of the JDK (tested with JDK 21 and 25), with no configuration, because it uses Netty's native BoringSSL engine. This applies to the binary protocol connections to the broker and the proxy. Both [client dependencies](pathname:///docs/client-libraries/java-setup) include the engine: the unshaded `pulsar-client-v5-all` resolves `io.netty:netty-tcnative-boringssl-static` (with its platform libraries) transitively, and `pulsar-client-v5-shaded` bundles a relocated copy.

```java
// Default: the native engine is used and offers X25519MLKEM768.
PulsarClient client = PulsarClient.builder()
        .serviceUrl("pulsar+ssl://broker.example.com:6651")
        .tlsTrustCertsFilePath("/path/to/ca.cert.pem")
        .build();
```

The client falls back to the JDK's TLS when you set `sslProvider` to `JDK`, use a JSSE provider, when the native library cannot be loaded for your platform, or when your build excludes `netty-tcnative-boringssl-static` from the dependency graph. In that case post-quantum protection depends on the JDK, as in the table above. For example, with Temurin 25.0.5 it works, and with JDK 21 the client falls back to classical key exchange. Check the resolved dependency graph if you slim down the client's dependencies.

## Other clients

| Client | What you need |
| --- | --- |
| Go | Build with Go 1.24 or later. The client does not set `CurvePreferences`, so it follows the Go default, which offers `X25519MLKEM768`. Go decides this from the toolchain version and the `go` line of your main module's `go.mod`, so set that line to `go 1.24` or later |
| C++ | Link against OpenSSL 3.5 or later. The client does not restrict key-exchange groups, so it follows the linked OpenSSL. The packages built with vcpkg (Pulsar C++ client 4.1.0 and later) require OpenSSL 3.6.1 or later |

For Go, you can read the negotiated group, or restrict it, through your own `tls.Config`:

```go
client, err := pulsar.NewClient(pulsar.ClientOptions{
    URL: "pulsar+ssl://broker.example.com:6651",
    TLSConfig: &tls.Config{
        RootCAs: caPool,
        // Optional. Refuse to connect unless the hybrid group is used.
        CurvePreferences: []tls.CurveID{tls.X25519MLKEM768},
    },
})
```

Restricting the groups this way makes the connection fail against a server without the hybrid group, instead of silently downgrading.

## BookKeeper

BookKeeper uses Netty for TLS between brokers and bookies and between bookies. When `tlsProvider` is `OpenSSL`, it uses the native engine if it is available, which negotiates `X25519MLKEM768` on any JDK. With `tlsProvider=JDK` it follows the JDK.

```properties
# bookkeeper.conf (bookies)
tlsProvider=OpenSSL
```

```properties
# broker.conf (the broker's BookKeeper client)
bookkeeper_tlsProvider=OpenSSL
```

## ZooKeeper

ZooKeeper's client and its quorum protocol use different TLS stacks.

- **Client connections** (the metadata store connection from brokers and bookies). ZooKeeper's Netty client defaults to the JDK's TLS, which on a JDK without JEP 527 means classical key exchange against a server that requires the hybrid group. Select the native engine with the system property `zookeeper.ssl.sslProvider=OPENSSL`, for example through `PULSAR_EXTRA_OPTS`, which works on any JDK:

  ```bash
  export PULSAR_EXTRA_OPTS="-Dzookeeper.ssl.sslProvider=OPENSSL"
  ```

- **Quorum connections** between ZooKeeper servers use the JDK's TLS only. They negotiate the hybrid group only on a JDK that implements JEP 527.

## Verify the negotiated group

Java's TLS API cannot report the negotiated key-exchange group on current JDKs, and neither can Netty's native engine, so Pulsar cannot show it for you. Check from outside with OpenSSL 3.5 or later. Offering only the hybrid group makes the handshake fail if the server does not support it:

```bash
openssl s_client -connect broker.example.com:6651 -tls1_3 \
  -groups X25519MLKEM768 </dev/null 2>&1 | grep -iE "negotiated|group|Verification"
```

A post-quantum connection prints a line like this:

```text
Negotiated TLS1.3 group: X25519MLKEM768
```

Run it against each TLS port you care about: the broker binary port (6651), the HTTPS port (8443), the proxy, and the bookie port. To verify a client, point it at a test TLS server that accepts only `X25519MLKEM768` and check that the connection succeeds. For example, an `openssl s_server -groups X25519MLKEM768` instance, or a Go `tls.Config` with `CurvePreferences: []tls.CurveID{tls.X25519MLKEM768}`.

:::caution

You cannot currently restrict a Pulsar listener to accept only post-quantum key exchange. A broker or proxy that supports the hybrid group still accepts clients that offer only classical groups. Use the probe above to find clients and components that still fall back.

:::

## Compatibility summary

| Component | Default engine | Hybrid key exchange by default | If it falls back |
| --- | --- | --- | --- |
| Broker and proxy, binary protocol | Netty native (BoringSSL) | Yes, on any JDK | `tlsProvider=JDK` or a missing native library: depends on the JDK |
| Broker and proxy, HTTPS | Conscrypt when available, else JDK | Yes with Conscrypt; with the JDK, only on JEP 527 JDKs | Depends on the JDK |
| Java client | Netty native (bundled) | Yes, regardless of the JDK | `sslProvider=JDK` or JSSE provider: depends on the JDK |
| Go client | Go `crypto/tls` | Go 1.24 or later | Classical `X25519` |
| C++ client | The linked OpenSSL | OpenSSL 3.5 or later | Classical `X25519` |
| BookKeeper | Netty native when `tlsProvider=OpenSSL` | Yes, on any JDK | `tlsProvider=JDK`: depends on the JDK |
| ZooKeeper client | JDK | Set `zookeeper.ssl.sslProvider=OPENSSL`, or use a JEP 527 JDK | Classical key exchange |
| ZooKeeper quorum | JDK | Only on a JEP 527 JDK | Classical key exchange |

This was tested with Pulsar 5.1 (development version): Netty 4.2 with `netty-tcnative` 2.0.86, BookKeeper 4.18, ZooKeeper 3.9.7, Go 1.25 and 1.26, OpenSSL 3.6 and 4.1, and the JDKs listed above. The Python and Node.js clients wrap the C++ client, and the .NET and Rust clients use the TLS stack of their runtime. They are not covered here: check them with the test server described in [Verify the negotiated group](#verify-the-negotiated-group). The Docker images were not tested either.
