# brokers

Operations about brokers


```shell
$ pulsar-admin brokers subcommand
```



## start-publish-trace

Temporarily trace successful publish receipts

**Command:**

```shell
$ pulsar-admin brokers start-publish-trace options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[--sample-rate]` | Sampling probability (0 through 1)|0.0|
| `[--min-duration-ms]` | Nonnegative inclusive latency threshold in ms|0|
| `[--period]` | Positive integer with a unit, for example 30s or 10m|null|
| `[--broker]` | Advertised broker ID|null|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|


## list

List active brokers of the cluster

**Command:**

```shell
$ pulsar-admin brokers list options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|


## leader-broker

Get the information of the leader broker

**Command:**

```shell
$ pulsar-admin brokers leader-broker options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|


## namespaces

List namespaces owned by the broker

**Command:**

```shell
$ pulsar-admin brokers namespaces options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[-u, --url]` | broker-url|null|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|


## update-dynamic-config

Update dynamic-serviceConfiguration of broker

**Command:**

```shell
$ pulsar-admin brokers update-dynamic-config options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[-c, --config]` | service-configuration name|null|
| `[-v, --value]` | service-configuration value|null|


## delete-dynamic-config

Delete dynamic-serviceConfiguration of broker

**Command:**

```shell
$ pulsar-admin brokers delete-dynamic-config options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[-c, --config]` | service-configuration name|null|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|


## list-dynamic-config

Get list of updatable configuration name

**Command:**

```shell
$ pulsar-admin brokers list-dynamic-config options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|


## get-all-dynamic-config

Get all overridden dynamic-configuration values

**Command:**

```shell
$ pulsar-admin brokers get-all-dynamic-config options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|


## get-internal-config

Get internal configuration information

**Command:**

```shell
$ pulsar-admin brokers get-internal-config options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|


## get-runtime-config

Get runtime configuration values

**Command:**

```shell
$ pulsar-admin brokers get-runtime-config options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|


## healthcheck

Run a health check against the broker

**Command:**

```shell
$ pulsar-admin brokers healthcheck options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|


## backlog-quota-check

Manually trigger backlogQuotaCheck

**Command:**

```shell
$ pulsar-admin brokers backlog-quota-check options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|


## version

Get the version of the currently connected broker

**Command:**

```shell
$ pulsar-admin brokers version options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|


## shutdown

Shutdown broker gracefully.

**Command:**

```shell
$ pulsar-admin brokers shutdown options
```

**Options:**

|Flag|Description|Default|
|---|---|---|
| `[--max-concurrent-unload-per-sec, -m]` | Max concurrent unload per second, if the value absent(value=0) means no concurrent limitation|0|
| `[--forced-terminate-topic, -f]` | Force terminate all topics on Broker|false|
| `[-h, --help]` | Show this help message and exit.|false|
| `[-v, --version]` | Print version information and exit.|false|

