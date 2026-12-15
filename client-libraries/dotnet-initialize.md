---
id: dotnet-initialize
title: Initialize C# client
sidebar_label: "Initialize"
description: Learn how to initialize C# client in Pulsar.
---


This section introduces some hands-on examples to initialize the Pulsar C# client.

The following example shows how to create a Pulsar C# client connected to localhost.

```csharp
using DotPulsar;

var client = PulsarClient.Builder().Build();
```

To create a Pulsar C# client by using the builder, you can specify the following options.

| Option | Description | Default |
| ---- | ---- | ---- |
| ServiceUrl | Set the service URL for the Pulsar cluster. | pulsar://localhost:6650 |
| RetryInterval | Set the time to wait before retrying an operation or a reconnection. | 3s |

## Enable TLS

To connect over TLS, use the `pulsar+ssl://` scheme. The client verifies the broker certificate chain by default. If the CA is not trusted on the host, add it explicitly. Verification of the certificate name (hostname) is off by default, so enable it with `VerifyCertificateName`:

```csharp
var ca = new X509Certificate2("ca.cert.pem");
// For mTLS, also load the client certificate and its private key.
var clientCertificate = X509Certificate2.CreateFromPemFile("client.cert.pem", "client.key.pem");

var client = PulsarClient.Builder()
                         .ServiceUrl(new Uri("pulsar+ssl://broker.example.com:6651"))
                         .TrustedCertificateAuthority(ca)
                         .VerifyCertificateName(true)
                         .AuthenticateUsingClientCertificate(clientCertificate)
                         .Build();
```

To create the certificates and configure the broker, see [Transport encryption using TLS](pathname:///docs/next/security-tls-transport).

**Post-quantum key exchange.** The C# client uses the TLS stack of the .NET runtime on your platform, which Pulsar does not control. This has not been verified, so check your setup as described in [Post-quantum TLS key exchange](pathname:///docs/next/security-post-quantum#verify-the-negotiated-group).
