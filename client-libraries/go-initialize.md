---
id: go-initialize
title: Initialize Pulsar Go client
sidebar_label: "Initialize"
description: Learn how to initialize Go client in Pulsar.
---

To interact with Pulsar, you need a [`Client`](https://pkg.go.dev/github.com/apache/pulsar-client-go/pulsar#Client) object first.

You can create a client object using the [`NewClient`](https://pkg.go.dev/github.com/apache/pulsar-client-go/pulsar#NewClient) function, passing in a [`ClientOptions`](https://pkg.go.dev/github.com/apache/pulsar-client-go/pulsar#ClientOptions) object.

Here's an example:

```go
import (
    "log"
    "time"

    "github.com/apache/pulsar-client-go/pulsar"
)

func main() {
    client, err := pulsar.NewClient(pulsar.ClientOptions{
        URL:               "pulsar://localhost:6650",
        OperationTimeout:  30 * time.Second,
        ConnectionTimeout: 30 * time.Second,
    })
    if err != nil {
        log.Fatalf("Could not instantiate Pulsar client: %v", err)
    }

    defer client.Close()
}
```

If you have multiple brokers, you can initiate a client object as below.

```go
import (
    "log"
    "time"
    "github.com/apache/pulsar-client-go/pulsar"
)

func main() {
    client, err := pulsar.NewClient(pulsar.ClientOptions{
        URL: "pulsar://localhost:6650,localhost:6651,localhost:6652",
        OperationTimeout:  30 * time.Second,
        ConnectionTimeout: 30 * time.Second,
    })
    if err != nil {
        log.Fatalf("Could not instantiate Pulsar client: %v", err)
    }

    defer client.Close()
}
```

For all configurable parameters, see [`ClientOptions`](https://pkg.go.dev/github.com/apache/pulsar-client-go/pulsar#ClientOptions).

## Enable TLS

To connect over TLS, use the `pulsar+ssl://` scheme and point the client at the CA that signed the broker certificate. Hostname verification is off by default in the Go client, so enable it with `TLSValidateHostname`:

```go
client, err := pulsar.NewClient(pulsar.ClientOptions{
    URL:                   "pulsar+ssl://broker.example.com:6651",
    TLSTrustCertsFilePath: "/path/to/ca.cert.pem",
    TLSValidateHostname:   true,
    // For mTLS, also set the client certificate and key.
    Authentication: pulsar.NewAuthenticationTLS("/path/to/client.cert.pem", "/path/to/client.key-pk8.pem"),
})
```

For full control, pass your own [`tls.Config`](https://pkg.go.dev/crypto/tls#Config) in `ClientOptions.TLSConfig`. To create the certificates and configure the broker, see [Transport encryption using TLS](pathname:///docs/next/security-tls-transport).

**Post-quantum key exchange.** The Go client uses Go's `crypto/tls`, which offers the hybrid post-quantum key exchange `X25519MLKEM768` by default from Go 1.24. Build with Go 1.24 or later and set the `go` line of your `go.mod` to `go 1.24` or later; you need no client configuration. See [Post-quantum TLS key exchange](pathname:///docs/next/security-post-quantum#other-clients).
