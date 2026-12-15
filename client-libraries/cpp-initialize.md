---
id: cpp-initialize
title: Initialize a C++ client object
sidebar_label: "Initialize"
description: Learn how to Initialize C++ client in Pulsar.
---

You can instantiate a Client object using just a URL for the target Pulsar [cluster](pathname:///docs/reference-terminology#cluster) like this:

```cpp
Client client("pulsar://localhost:6650");
```

:::note

If you run a cluster in [standalone mode](pathname:///docs/getting-started-standalone), the broker is available at the `pulsar://localhost:6650` URL by default.

:::

## Enable TLS

To connect over TLS, use the `pulsar+ssl://` scheme and point the client at the CA that signed the broker certificate. Hostname verification is off by default in the C++ client, so enable it with `setValidateHostName`:

```cpp
ClientConfiguration config;
config.setTlsTrustCertsFilePath("/path/to/ca.cert.pem");
config.setValidateHostName(true);
// For mTLS, also set the client certificate and key.
config.setAuth(AuthTls::create("/path/to/client.cert.pem", "/path/to/client.key-pk8.pem"));

Client client("pulsar+ssl://broker.example.com:6651", config);
```

To create the certificates and configure the broker, see [Transport encryption using TLS](pathname:///docs/next/security-tls-transport).

**Post-quantum key exchange.** The C++ client does not restrict key-exchange groups, so it negotiates the hybrid post-quantum key exchange `X25519MLKEM768` when the OpenSSL it is linked against supports it, which is OpenSSL 3.5 or later. You need no client configuration. Packages built with vcpkg (C++ client 4.1.0 and later) require OpenSSL 3.6.1 or later. See [Post-quantum TLS key exchange](pathname:///docs/next/security-post-quantum#other-clients).
