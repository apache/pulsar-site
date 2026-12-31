---
id: node-initialize
title: Initialize Node.js client
sidebar_label: "Initialize"
description: Learn how to initialize Node.js client in Pulsar.
---


To interact with Pulsar, you first need a client object. You can create a client instance using a `new` operator and the `Client` method, passing in a client options object.

Here is an example:

```javascript
const Pulsar = require('pulsar-client');

(async () => {
  const client = new Pulsar.Client({
    serviceUrl: 'pulsar://localhost:6650',
  });

  await client.close();
})();
```

For a complete list of client configurations, see [here](node-configs.md#client-configuration).

## Enable TLS

To connect over TLS, use the `pulsar+ssl://` scheme. If you do not set `tlsTrustCertsFilePath`, the client uses the CA bundle shipped with the package. Hostname verification is off by default in the Node.js client, so enable it with `tlsValidateHostname`:

```javascript
const Pulsar = require('pulsar-client');

(async () => {
  const client = new Pulsar.Client({
    serviceUrl: 'pulsar+ssl://broker.example.com:6651',
    tlsTrustCertsFilePath: '/path/to/ca.cert.pem',
    tlsValidateHostname: true,
    // For mTLS, also set the client certificate and key.
    authentication: new Pulsar.AuthenticationTls({
      certificatePath: '/path/to/client.cert.pem',
      privateKeyPath: '/path/to/client.key-pk8.pem',
    }),
  });

  await client.close();
})();
```

To create the certificates and configure the broker, see [Transport encryption using TLS](pathname:///docs/next/security-tls-transport).

**Post-quantum key exchange.** The Node.js client wraps the [C++ client](cpp-initialize.md), so the key exchange depends on the TLS library the client was built with. The hybrid post-quantum key exchange `X25519MLKEM768` needs OpenSSL 3.5 or later. This has not been verified for the published packages, so check your setup as described in [Post-quantum TLS key exchange](pathname:///docs/next/security-post-quantum#verify-the-negotiated-group).
