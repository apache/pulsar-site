---
id: python-initialize
title: Initialize Python client
sidebar_label: "Initialize"
description: Learn how to initialize Python client in Pulsar.
---

You can instantiate a Client object using just a URL for the target Pulsar [cluster](pathname:///docs/reference-terminology#cluster) like this:

```python
import pulsar

client = pulsar.Client('pulsar://localhost:6650')
```

:::note

If you run a cluster in [standalone mode](pathname:///docs/getting-started-standalone), the broker is available at the `pulsar://localhost:6650` URL by default.

:::

## Enable TLS

To connect over TLS, use the `pulsar+ssl://` scheme. If you do not set `tls_trust_certs_file_path`, the client trusts the CA bundle from `certifi`. Hostname verification is off by default in the Python client, so enable it with `tls_validate_hostname`:

```python
import pulsar

client = pulsar.Client('pulsar+ssl://broker.example.com:6651',
                       tls_trust_certs_file_path='/path/to/ca.cert.pem',
                       tls_validate_hostname=True,
                       # For mTLS, also set the client certificate and key.
                       authentication=pulsar.AuthenticationTLS(
                           '/path/to/client.cert.pem', '/path/to/client.key-pk8.pem'))
```

To create the certificates and configure the broker, see [Transport encryption using TLS](pathname:///docs/next/security-tls-transport).

**Post-quantum key exchange.** The Python client wraps the [C++ client](cpp-initialize.md), so the key exchange depends on the TLS library the client was built with. The hybrid post-quantum key exchange `X25519MLKEM768` needs OpenSSL 3.5 or later. This has not been verified for the published wheels, so check your setup as described in [Post-quantum TLS key exchange](pathname:///docs/next/security-post-quantum#verify-the-negotiated-group).
