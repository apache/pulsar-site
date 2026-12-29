# Broker

## Required
### clusterName
Name of the cluster to which this broker belongs to

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

## Optional
### topicFactoryClassName
Factory class-name to create topic with custom workflow

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `true`

**Category**: 

### zookeeperSessionExpiredPolicy
There are two policies to apply when broker metadata session expires: session expired happens, "shutdown" or "reconnect". 

 With "shutdown", the broker will be restarted.

 With "reconnect", the broker will keep serving the topics, while attempting to recreate a new session.

**Type**: `org.apache.pulsar.broker.MetadataSessionExpiredPolicy`

**Default**: `reconnect`

**Dynamic**: `false`

**Category**: 

### authenticationEnabled
Enable authentication

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Authentication

### authenticationProviders
Authentication provider name list, which is a list of class names

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: Authentication

### authenticationRefreshCheckSeconds
Interval of time for checking for expired authentication credentials

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Authentication

### brokerClientAuthenticationParameters
Authentication parameters of the authentication plugin the broker is using to connect to other brokers

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `true`

**Category**: Authentication

### brokerClientAuthenticationPlugin
Authentication settings of the broker itself. 

Used when the broker connects to other brokers, either in same or other clusters. Default uses plugin which disables authentication

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.client.impl.auth.AuthenticationDisabled`

**Dynamic**: `true`

**Category**: Authentication

### brokerClientCertificateFilePath
TLS certificate file for internal client, used by the internal client to authenticate with Pulsar brokers

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `false`

**Category**: Authentication

### brokerClientKeyFilePath
TLS private key file for internal client, used by the internal client to authenticate with Pulsar brokers

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `false`

**Category**: Authentication

### brokerClientTrustCertsFilePath
TLS trusted certificate file for internal client, used by the internal client to authenticate with Pulsar brokers

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `false`

**Category**: Authentication

### strictAuthMethod
Strictly enforce authentication method. If specified, Pulsar will only attempt to authenticate with the provided method. If no method is provided, authentication fails.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Authentication

### anonymousUserRole
When this parameter is not empty, unauthenticated users perform as anonymousUserRole

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Authorization

### authenticateOriginalAuthData
If this flag is set then the broker authenticates the original Auth data else it just accepts the originalPrincipal and authorizes it (if required). Set false for TLS client-certificate authentication through a proxy, since the broker receives the proxy certificate rather than the client certificate. Also set false for SASL authentication through a proxy, since the client-proxy handshake cannot be replayed as a separate client-broker handshake.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Authorization

### authorizationAllowWildcardsMatching
Allow wildcard matching in authorization

(wildcard matching only applicable if wildcard-char: * presents at first or last position eg: *.pulsar.service, pulsar.service.*)

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Authorization

### authorizationEnabled
Enforce authorization

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Authorization

### authorizationProvider
Authorization provider fully qualified class-name

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.authorization.PulsarAuthorizationProvider`

**Dynamic**: `false`

**Category**: Authorization

### proxyRoles
Role names that are treated as `proxy roles`. 

If the broker sees a request with role as proxyRoles - it will demand to see the original client role or certificate.

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: Authorization

### superUserRoles
Role names that are treated as `super-user`, meaning they will be able to do all admin operations and publish/consume from all topics

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `true`

**Category**: Authorization

### additionalServletDirectory
The directory to locate broker additional servlet

**Type**: `java.lang.String`

**Default**: `./brokerAdditionalServlet`

**Dynamic**: `false`

**Category**: Broker Plugin

### additionalServlets
List of broker additional servlet to load, which is a list of broker additional servlet names

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: Broker Plugin

### functionsWorkerEnablePackageManagement
Flag indicates enabling or disabling function worker using unified PackageManagement service.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Functions

### functionsWorkerEnabled
Flag indicates enabling or disabling function worker on brokers

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Functions

### functionsWorkerServiceNarPackage
The nar package for the function worker service

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `false`

**Category**: Functions

### disableHttpDebugMethods
If true, the broker will reject all HTTP requests using the TRACE and TRACK verbs.
 This setting may be necessary if the broker is deployed into an environment that uses http port
 scanning and flags web servers allowing the TRACE method as insecure.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: HTTP

### httpMaxRequestHeaderSize
  The maximum size in bytes of the request header.
  Larger headers will allow for more and/or larger cookies plus larger form content encoded in a URL.
  However, larger headers consume more memory and can make a server more vulnerable to denial of service
  attacks.


**Type**: `int`

**Default**: `8192`

**Dynamic**: `false`

**Category**: HTTP

### httpMaxRequestSize
If \>0, it will reject all HTTP requests with bodies larged than the configured limit

**Type**: `long`

**Default**: `-1`

**Dynamic**: `false`

**Category**: HTTP

### httpMaxResponseHeaderSize
  The maximum size in bytes of the response header.
  Larger headers will allow for larger response headers such as message properties
  in the Admin API message inspection endpoints (getMessageById, peekNthMessage,
  examineMessage). However, larger headers consume more memory and can make a server
  more vulnerable to denial of service attacks.


**Type**: `int`

**Default**: `8192`

**Dynamic**: `false`

**Category**: HTTP

### httpRequestsFailOnUnknownPropertiesEnabled
Admin API fail on unknown request parameter in request-body. see PIP-179. Default false.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: HTTP

### httpRequestsLimitEnabled
Enable the enforcement of limits on the incoming HTTP requests

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: HTTP

### httpRequestsMaxPerSecond
Max HTTP requests per seconds allowed. The excess of requests will be rejected with HTTP code 429 (Too many requests)

**Type**: `double`

**Default**: `100.0`

**Dynamic**: `false`

**Category**: HTTP

### httpServerIdleTimeout
Idle timeout for HTTP server connections in milliseconds.

**Type**: `int`

**Default**: `30000`

**Dynamic**: `false`

**Category**: HTTP

### brokerClientSslProvider
The TLS Provider used by internal client to authenticate with other Pulsar brokers

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### brokerClientTlsCiphers
Specify the tls cipher the internal client will use to negotiate during TLS Handshake (a comma-separated list of ciphers).

Examples:- [TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256].
 used by the internal client to authenticate with Pulsar brokers

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### brokerClientTlsEnabledWithKeyStore
Whether internal client use KeyStore type to authenticate with other Pulsar brokers

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### brokerClientTlsKeyStore
TLS KeyStore path for internal client,  used by the internal client to authenticate with Pulsar brokers

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### brokerClientTlsKeyStorePassword
TLS KeyStore password for internal client,  used by the internal client to authenticate with Pulsar brokers

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### brokerClientTlsKeyStoreType
TLS KeyStore type configuration for internal client: JKS, PKCS12, used by the internal client to authenticate with Pulsar brokers

**Type**: `java.lang.String`

**Default**: `JKS`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### brokerClientTlsProtocols
Specify the tls protocols the broker will use to negotiate during TLS handshake (a comma-separated list of protocol names).

Examples:- [TLSv1.3, TLSv1.2] 
 used by the internal client to authenticate with Pulsar brokers

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### brokerClientTlsTrustStore
TLS TrustStore path for internal client,  used by the internal client to authenticate with Pulsar brokers

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### brokerClientTlsTrustStorePassword
TLS TrustStore password for internal client,  used by the internal client to authenticate with Pulsar brokers

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### brokerClientTlsTrustStoreType
TLS TrustStore type configuration for internal client: JKS, PKCS12  used by the internal client to authenticate with Pulsar brokers

**Type**: `java.lang.String`

**Default**: `JKS`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### tlsEnabledWithKeyStore
Enable TLS with KeyStore type configuration in broker

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### tlsKeyStore
TLS KeyStore path in broker

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### tlsKeyStorePassword
TLS KeyStore password for broker

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### tlsKeyStoreType
TLS KeyStore type configuration in broker: JKS, PKCS12

**Type**: `java.lang.String`

**Default**: `JKS`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### tlsProvider
Select the TLS engine for the broker service: either OPENSSL or JDK.
Leave unset (the default) to let Pulsar choose the engine: the native OpenSSL engine when a
netty-tcnative binary is available for the platform, otherwise the JDK engine.
To pin a JSSE (SSLContext) provider such as BCJSSE or Conscrypt, use jsseProvider instead.
For compatibility this key stays overloaded across both axes: a value that is not an engine
literal (JDK, OPENSSL, OPENSSL_REFCNT) is read as a JSSE provider name and routed to
jsseProvider, which takes precedence when both are set.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### tlsTrustStore
TLS TrustStore path in broker

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### tlsTrustStorePassword
TLS TrustStore password for broker, null means empty password.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### tlsTrustStoreType
TLS TrustStore type configuration in broker: JKS, PKCS12

**Type**: `java.lang.String`

**Default**: `JKS`

**Dynamic**: `false`

**Category**: KeyStoreTLS

### defaultNamespaceBundleSplitAlgorithm
Default algorithm name for namespace bundle split

**Type**: `java.lang.String`

**Default**: `range_equally_divide`

**Dynamic**: `true`

**Category**: Load Balancer

### flowOrQpsDifferenceThresholdPercentage
In FlowOrQpsEquallyDivideBundleSplitAlgorithm, if msgRate \>= loadBalancerNamespaceBundleMaxMsgRate *  (100 + flowOrQpsDifferenceThresholdPercentage)/100.0  or throughput \>=  loadBalancerNamespaceBundleMaxBandwidthMbytes *  (100 + flowOrQpsDifferenceThresholdPercentage)/100.0,  execute split bundle

**Type**: `int`

**Default**: `10`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalanceSheddingDelayInSeconds
Delay (in seconds) to the next unloading cycle after unloading. The logic tries to give enough time for brokers to recompute load after unloading. The bigger value will delay the next unloading cycle longer. (only used in load balancer extension TransferShedder)

**Type**: `long`

**Default**: `180`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerAutoBundleSplitEnabled
enable/disable automatic namespace bundle split

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerAutoUnloadSplitBundlesEnabled
enable/disable automatic unloading of split bundles

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerAverageResourceUsageDifferenceThresholdPercentage
Average resource usage difference threshold to determine a broker whether to be a best candidate in LeastResourceUsageWithWeight.(eg: broker1 with 10% resource usage with weight and broker2 with 30% and broker3 with 80% will have 40% average resource usage. The placement strategy can select broker1 and broker2 as best candidates.)

**Type**: `int`

**Default**: `10`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerAvgShedderHighThreshold
The high threshold for the difference between the highest and lowest loaded brokers.

**Type**: `int`

**Default**: `40`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerAvgShedderHitCountHighThreshold
The number of times the high threshold is triggered before the bundle is unloaded.

**Type**: `int`

**Default**: `2`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerAvgShedderHitCountLowThreshold
The number of times the low threshold is triggered before the bundle is unloaded.

**Type**: `int`

**Default**: `8`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerAvgShedderLowThreshold
The low threshold for the difference between the highest and lowest loaded brokers.

**Type**: `int`

**Default**: `15`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerBandwidthInResourceWeight
BandwidthIn Resource Usage Weight

**Type**: `double`

**Default**: `1.0`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerBandwidthOutResourceWeight
BandwidthOut Resource Usage Weight

**Type**: `double`

**Default**: `1.0`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerBandwithInResourceWeight
BandwidthIn Resource Usage Weight, Deprecated: Use loadBalancerBandwidthInResourceWeight

**Type**: `double`

**Default**: `1.0`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerBandwithOutResourceWeight
BandwidthOut Resource Usage Weight, Deprecated: Use loadBalancerBandwidthOutResourceWeight

**Type**: `double`

**Default**: `1.0`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerBrokerLoadDataTTLInSeconds
Broker load data time to live (TTL in seconds). The logic tries to avoid (possibly unavailable) brokers with out-dated load data, and those brokers will be ignored in the load computation. When tuning this value, please consider loadBalancerReportUpdateMaxIntervalMinutes. The current default value is loadBalancerReportUpdateMaxIntervalMinutes * 120, reflecting twice the duration in seconds. (only used in load balancer extension TransferShedder)

**Type**: `long`

**Default**: `1800`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerBrokerLoadTargetStd
The target standard deviation of the resource usage across brokers (100% resource usage is 1.0 load). The shedder logic tries to distribute bundle load across brokers to meet this target std. The smaller value will incur load balancing more frequently. (only used in load balancer extension TransferShedder)

**Type**: `double`

**Default**: `0.25`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerBrokerMaxTopics
Usage threshold to allocate max number of topics to broker

**Type**: `int`

**Default**: `50000`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerBrokerOverloadedThresholdPercentage
Usage threshold to determine a broker as over-loaded

**Type**: `int`

**Default**: `85`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerBrokerThresholdShedderPercentage
Usage threshold to determine a broker whether to start threshold shedder

**Type**: `int`

**Default**: `10`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerBundleUnloadMinThroughputThreshold
Bundle unload minimum throughput threshold (MB)

**Type**: `double`

**Default**: `10.0`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerCPUResourceWeight
CPU Resource Usage Weight

**Type**: `double`

**Default**: `1.0`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerDebugModeEnabled
Option to enable the debug mode for the load balancer logics. The debug mode prints more logs to provide more information such as load balance states and decisions. (only used in load balancer extension logics)

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerDirectMemoryResourceWeight
Direct Memory Resource Usage Weight. Direct memory usage cannot accurately reflect the machine's load, and it is not recommended to use it to score the machine's load.

**Type**: `double`

**Default**: `0.0`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerDistributeBundlesEvenlyEnabled
Enable/disable distributing bundles evenly across brokers when a bundle is assigned. When enabled, the candidate brokers for a new assignment are first narrowed to those owning the fewest bundles of that namespace, before the placement strategy runs. This overrides load-aware placement and can discard the destination the AvgShedder shedding strategy planned for an unloaded bundle, so it is disabled by default since 5.0.0 (it was enabled before). Bundles of the system namespace are always distributed evenly.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerEnabled
Enable load balancer

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerHistoryResourcePercentage
Resource history Usage Percentage When adding new resource usage info

**Type**: `double`

**Default**: `0.9`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerHostUsageCheckIntervalMinutes
Frequency of report to collect, in minutes

**Type**: `int`

**Default**: `1`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerInFlightServiceUnitStateWaitingTimeInMillis
Time to wait before fixing any stuck in-flight service unit states. The leader monitor fixes any in-flight service unit(bundle) states by reassigning the ownerships if stuck too long, longer than this period.(only used in load balancer extension logics)

**Type**: `long`

**Default**: `30000`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerLoadDataWriteBatchDelayMillis
Delay in milliseconds between completion of one load data write batch and the next batch on the ModularLoadManagerImpl leader. Applies only when loadBalancerLoadDataWriteBatchSize is positive. Zero disables the delay.

**Type**: `long`

**Default**: `100`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerLoadDataWriteBatchSize
Maximum number of bundle and broker time-average metadata writes per batch on the ModularLoadManagerImpl leader. Zero (default) submits the whole round at once. Set a positive value, for example 32, to pace large clusters and avoid a burst of metadata store writes.

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerLoadPlacementStrategy
load balance placement strategy. Default is AvgShedder since 5.0.0 (LeastLongTermMessageRate before), which binds placement to the AvgShedder shedding strategy so that unloaded bundles land on the broker the shedder chose for them. It only takes effect together with loadBalancerLoadSheddingStrategy=AvgShedder; with any other shedding strategy the broker falls back to LeastLongTermMessageRate placement and logs a warning.

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.loadbalance.impl.AvgShedder`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerLoadSheddingStrategy
load balance load shedding strategy (It requires broker restart if value is changed using dynamic config). Default is AvgShedder since 5.0.0 (ThresholdShedder was the default from 2.10.0 to 4.x). AvgShedder implements both the shedding and the placement strategy and must be paired with loadBalancerLoadPlacementStrategy=AvgShedder; when a different shedding strategy is configured, an AvgShedder placement strategy falls back to LeastLongTermMessageRate.

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.loadbalance.impl.AvgShedder`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerMaxNumberOfBrokerSheddingPerCycle
Maximum number of brokers to unload bundle load for each unloading cycle. The bigger value will incur more unloading/transfers for each unloading cycle. (only used in load balancer extension TransferShedder)

**Type**: `int`

**Default**: `3`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerMaxNumberOfBundlesInBundleLoadReport
Max number of bundles in bundle load report from each broker. The load balancer distributes bundles across brokers, based on topK bundle load data and other broker load data.The bigger value will increase the overhead of reporting many bundles in load data. Used for ExtensibleLoadManagerImpl and ModularLoadManagerImpl, default value is 10. User can disable the bundle filtering feature of ModularLoadManagerImpl by setting to -1.Enabling this feature can reduce the pressure on the zookeeper when doing load report.WARNING: too small value could result in a long load balance time.

**Type**: `int`

**Default**: `10`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerMaxNumberOfBundlesToSplitPerCycle
Max number of bundles to split to per cycle. (only used in load balancer extension logics)

**Type**: `int`

**Default**: `10`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerMsgRateDifferenceShedderThreshold
Message-rate percentage threshold between highest and least loaded brokers for uniform load shedding. (eg: broker1 with 50K msgRate and broker2 with 30K msgRate will have 66% msgRate difference and load balancer can unload bundles from broker-1 to broker-2)

**Type**: `double`

**Default**: `50.0`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerMsgThroughputMultiplierDifferenceShedderThreshold
Message-throughput threshold between highest and least loaded brokers for uniform load shedding. (eg: broker1 with 450MB msgRate and broker2 with 100MB msgRate will have 4.5 times msgThroughout difference and load balancer can unload bundles from broker-1 to broker-2)

**Type**: `double`

**Default**: `4.0`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerMultiPhaseBundleUnload
Enables the multi-phase unloading of bundles. Set to true, forwards destination broker information to consumers and producers during bundle unload, allowing them to quickly reconnect to the broker without performing an additional topic lookup.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerNamespaceBundleMaxBandwidthMbytes
maximum bandwidth (in + out) in a bundle, otherwise bundle split will be triggered

**Type**: `int`

**Default**: `100`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerNamespaceBundleMaxMsgRate
maximum msgRate (in + out) in a bundle, otherwise bundle split will be triggered

**Type**: `int`

**Default**: `30000`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerNamespaceBundleMaxSessions
maximum sessions (producers + consumers) in a bundle, otherwise bundle split will be triggered(disable threshold check with value -1)

**Type**: `int`

**Default**: `1000`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerNamespaceBundleMaxTopics
maximum topics in a bundle, otherwise bundle split will be triggered

**Type**: `int`

**Default**: `1000`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerNamespaceBundleSplitConditionHitCountThreshold
Threshold to the consecutive count of fulfilled split conditions. If the split scheduler consecutively finds bundles that meet split conditions many times bigger than this threshold, the scheduler will trigger splits on the bundles (if the number of bundles is less than loadBalancerNamespaceMaximumBundles). (only used in load balancer extension logics)

**Type**: `int`

**Default**: `3`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerNamespaceMaximumBundles
maximum number of bundles in a namespace

**Type**: `int`

**Default**: `128`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerOverrideBrokerNicSpeedGbps
Option to override the auto-detected network interfaces max speed

**Type**: `java.util.Optional`

**Default**: `Optional.empty`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerOverrideBrokerNics
Option to override the auto-detected network interfaces

**Type**: `java.util.List`

**Default**: `[]`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerReportUpdateMaxIntervalMinutes
Min delay of load report to collect, in minutes

**Type**: `int`

**Default**: `15`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerReportUpdateMinIntervalMillis
maximum interval to update load report

**Type**: `int`

**Default**: `5000`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerReportUpdateThresholdPercentage
Percentage of change to trigger load report update

**Type**: `int`

**Default**: `10`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerResourceQuotaUpdateIntervalMinutes
Interval to flush dynamic resource quota to ZooKeeper

**Type**: `int`

**Default**: `15`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerServiceUnitStateMaxConcurrentOverrides
Specify the maximum number of concurrent orphan bundle ownership overrides. The leader broker triggers these overrides upon detecting orphaned bundles. It identifies orphan bundle ownerships by periodically scanning ownership data and monitoring for broker shutdowns or inactive states.

**Type**: `int`

**Default**: `64`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerServiceUnitStateMonitorIntervalInSeconds
Interval between service unit state monitor checks. The service unit(bundle) state channel is periodically monitored by the leader broker at this interval to fix any orphan bundle ownerships, stuck in-flight states, and other cleanup jobs.`loadBalancerServiceUnitStateTombstoneDelayTimeInSeconds` * 1000 must be bigger than `loadBalancerInFlightServiceUnitStateWaitingTimeInMillis`.(only used in load balancer extension logics)

**Type**: `long`

**Default**: `60`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerServiceUnitStateTombstoneDelayTimeInSeconds
After this delay, the service-unit state channel tombstones any service units (e.g., bundles) in semi-terminal states. For example, after splits, parent bundles will be `deleted`, and then after this delay, the parent bundles' state will be `tombstoned` in the service-unit state channel. Pulsar does not immediately remove such semi-terminal states to avoid unnecessary system confusion, as the bundles in the `tombstoned` state might temporarily look available to reassign. Rarely, one could lower this delay in order to aggressively clean the service-unit state channel when there are a large number of bundles. minimum value = 30 secs(only used in load balancer extension logics)

**Type**: `long`

**Default**: `3600`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerServiceUnitTableViewSyncer
Specify ServiceUnitTableViewSyncer to sync service unit(bundle) states between metadata store and system topic table views during migration from one to the other. One could enable this syncer before migration and disable it after the migration finishes. It accepts `MetadataStoreToSystemTopicSyncer` or `SystemTopicToMetadataStoreSyncer` to enable it. It accepts `None` to disable it.

**Type**: `org.apache.pulsar.broker.ServiceConfiguration.ServiceUnitTableViewSyncerType`

**Default**: `None`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerSheddingBundlesWithPoliciesEnabled
Option to automatically unload namespace bundles with affinity(isolation) or anti-affinity group policies.Such bundles are not ideal targets to auto-unload as destination brokers are limited.(only used in load balancer extension logics)

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerSheddingConditionHitCountThreshold
Threshold to the consecutive count of fulfilled shedding(unload) conditions. If the unload scheduler consecutively finds bundles that meet unload conditions many times bigger than this threshold, the scheduler will shed the bundles. The bigger value will incur less bundle unloading/transfers. (only used in load balancer extension TransferShedder)

**Type**: `int`

**Default**: `3`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerSheddingEnabled
Enable/disable automatic bundle unloading for load-shedding

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerSheddingExcludedNamespaces
The namespaces to be excluded from load shedding

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerSheddingGracePeriodMinutes
Prevent the same topics to be shed and moved to other broker more than once within this timeframe

**Type**: `long`

**Default**: `30`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerSheddingIntervalMinutes
Load shedding interval. 

Broker periodically checks whether some traffic should be offload from some over-loaded broker to other under-loaded brokers

**Type**: `int`

**Default**: `1`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerSplitIntervalMinutes
Service units'(bundles) split interval. Broker periodically checks whether some service units(e.g. bundles) should split if they become hot-spots. (only used in load balancer extension logics)

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerTransferEnabled
Option to enable the bundle transfer mode when distributing bundle loads. On: transfer bundles from overloaded brokers to underloaded -- pre-assigns the destination broker upon unloading). Off: unload bundles from overloaded brokers -- post-assigns the destination broker upon lookups). (only used in load balancer extension TransferShedder)

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Load Balancer

### loadManagerClassName
Name of load manager to use

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.loadbalance.impl.ModularLoadManagerImpl`

**Dynamic**: `true`

**Category**: Load Balancer

### loadManagerMigrationEnabled
When load manager migration is enabled, the broker will redirect requests to another broker if the load manager on the current broker is not using the load manager of the latest service lookup data available in the metadata store.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Load Balancer

### loadManagerServiceUnitStateTableViewClassName
Name of ServiceUnitStateTableView implementation class to use

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.loadbalance.extensions.channel.ServiceUnitStateTableViewImpl`

**Dynamic**: `false`

**Category**: Load Balancer

### lowerBoundarySheddingEnabled
When [current usage < average usage - threshold], the broker with the highest load will be triggered to unload

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Load Balancer

### maxUnloadBundleNumPerShedding
In each shedding round of UniformLoadShedder or AvgShedder, the maximum number of bundles that can be unloaded. The default value is -1, which means no limit

**Type**: `int`

**Default**: `-1`

**Dynamic**: `true`

**Category**: Load Balancer

### maxUnloadPercentage
In the UniformLoadShedder and AvgShedder strategy, the maximum unload ratio: the share of the load difference between the highest and the lowest loaded broker that is moved in one shedding cycle. Default is 0.5 since 5.0.0 (0.2 before), which lets AvgShedder equalize the load of the two brokers in a single cycle.

**Type**: `double`

**Default**: `0.5`

**Dynamic**: `true`

**Category**: Load Balancer

### minUnloadMessage
In the UniformLoadShedder and AvgShedder strategy, the minimum message that triggers unload.

**Type**: `int`

**Default**: `1000`

**Dynamic**: `true`

**Category**: Load Balancer

### minUnloadMessageThroughput
In the UniformLoadShedder and AvgShedder strategy, the minimum throughput that triggers unload.

**Type**: `int`

**Default**: `1048576`

**Dynamic**: `true`

**Category**: Load Balancer

### namespaceBundleUnloadingTimeoutMs
Time to wait for the unloading of a namespace bundle

**Type**: `long`

**Default**: `60000`

**Dynamic**: `true`

**Category**: Load Balancer

### supportedNamespaceBundleSplitAlgorithms
Supported algorithms name for namespace bundle split

**Type**: `java.util.List`

**Default**: `[range_equally_divide, topic_count_equally_divide, specified_positions_divide, flow_or_qps_equally_divide]`

**Dynamic**: `true`

**Category**: Load Balancer

### topicBundleAssignmentStrategy
Name of topic bundle assignment strategy to use

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.common.naming.ConsistentHashingTopicBundleAssigner`

**Dynamic**: `false`

**Category**: Load Balancer

### aggregatePublisherStatsByProducerName
If true, aggregate publisher stats of PartitionedTopicStats by producerName

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Metrics

### allowedTopicPropertyKeysForMetrics
A comma-separated list of Topic Property keys that are allowed to be exposed as metrics.Only keys explicitly listed here will be exposed.

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: Metrics

### authenticateMetricsEndpoint
Whether the '/metrics' endpoint requires authentication. Defaults to false.'authenticationEnabled' must also be set for this to take effect.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Metrics

### exposeBundlesMetricsInPrometheus
Enable expose the broker bundles metrics.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Metrics

### exposeConsumerLevelMetricsInPrometheus
If true, export consumer level metrics otherwise namespace level

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Metrics

### exposeCustomTopicMetricLabelsEnabled
Enable or disable custom topic metric labels feature. If enabled, custom metric labels can be set on topics and will be exposed in metrics. Default is false.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Metrics

### exposeManagedCursorMetricsInPrometheus
If true, export managed cursor metrics

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Metrics

### exposeManagedLedgerMetricsInPrometheus
If true, export managed ledger metrics (aggregated by namespace)

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Metrics

### exposePreciseBacklogInPrometheus
Enable expose the precise backlog stats.
 Set false to use published counter and consumed counter to calculate,
 this would be more efficient but may be inaccurate. Default is false.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Metrics

### exposeProducerLevelMetricsInPrometheus
If true, export producer level metrics otherwise namespace level

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Metrics

### exposePublisherStats
If true, export publisher stats when returning topics stats from the admin rest api

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Metrics

### exposeSubscriptionBacklogAgeInPrometheus
Enable computing the age of the oldest unacknowledged message for each subscription and exposing it through topic stats and Prometheus.
 When disabled, the broker skips computing per-subscription backlog age and SubscriptionStats.oldestBacklogMessageAgeSeconds remains -1. Default is false.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Metrics

### exposeSubscriptionBacklogSizeInPrometheus
Enable expose the backlog size for each subscription when generating stats.
 Locking is used for fetching the status so default to false.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Metrics

### exposeTopicLevelMetricsInPrometheus
If true, export topic level metrics otherwise namespace level

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Metrics

### healthCheckMetricsUpdateTimeInSeconds
HealthCheck update frequency in seconds. Disable health check with value -1 (Default value -1)

**Type**: `int`

**Default**: `-1`

**Dynamic**: `false`

**Category**: Metrics

### jvmGCMetricsLoggerClassName
Classname of Pluggable JVM GC metrics logger that can log GC specific metrics

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Metrics

### metricsBufferResponse
Set to true to enable the broker to cache the metrics response; the default is false. The caching period is defined by `managedLedgerStatsPeriodSeconds`. The broker returns the same response for subsequent requests within the same period. Ensure that the scrape interval of your monitoring system matches the caching period.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Metrics

### metricsServletTimeoutMs
Time in milliseconds that metrics endpoint would time out. Default is 30s.
 Increase it if there are a lot of topics to expose topic-level metrics.
 Set it to 0 to disable timeout.

**Type**: `long`

**Default**: `30000`

**Dynamic**: `false`

**Category**: Metrics

### splitTopicAndPartitionLabelInPrometheus
Enable splitting topic and partition label in Prometheus.
 If enabled, a topic name will split into 2 parts, one is topic name without partition index,
 another one is partition index, e.g. (topic=xxx, partition=0).
 If the topic is a non-partitioned topic, -1 will be used for the partition index.
 If disabled, one label to represent the topic and partition, e.g. (topic=xxx-partition-0)
 Default is false.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Metrics

### statsUpdateFrequencyInSecs
Stats update frequency in seconds

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Metrics

### statsUpdateInitialDelayInSecs
Stats update initial delay in seconds

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Metrics

### enablePackagesManagement
Enable the packages management service or not

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Packages Management

### packagesManagementAllowLegacyJavaSerialization
Whether to accept reading legacy Java-serialized package metadata written by older brokers. A strict ObjectInputFilter allowlist is applied unconditionally whenever the legacy path runs. Defaults to true for upgrade compatibility; disable once all existing packages have been re-uploaded or rewritten via updateMeta. This default is scheduled to flip to false in a future release.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Packages Management

### packagesManagementJsonSerializationEnabled
Whether new package metadata writes use JSON (safe) or the legacy Java serialization format. Defaults to true. Set to false only as a temporary rollback path; the legacy format will be removed in a future release.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Packages Management

### packagesManagementLedgerRootPath
The bookkeeper ledger root path

**Type**: `java.lang.String`

**Default**: `/ledgers`

**Dynamic**: `false`

**Category**: Packages Management

### packagesManagementStorageProvider
The packages management service storage service provider

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.packages.management.storage.bookkeeper.BookKeeperPackagesStorageProvider`

**Dynamic**: `false`

**Category**: Packages Management

### packagesReplicas
When the packages storage provider is bookkeeper, you can use this configuration to
control the number of replicas for storing the package

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Packages Management

### activeConsumerFailoverConsistentHashing
Enable consistent hashing for selecting the active consumer in partitioned topics with Failover subscription type. Supporting Java clients generate an internal instance id to keep same-name partitioned Failover consumers ordered in both modulo and consistent-hashing modes. Other clients should use distinct consumer names. For non-partitioned topics, consistent hashing is used by default.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Policies

### activeConsumerFailoverDelayTimeMillis
How long to delay rewinding cursor and dispatching messages when active consumer is changed

**Type**: `int`

**Default**: `1000`

**Dynamic**: `false`

**Category**: Policies

### additionalSystemCursorNames
Additional system subscriptions that will be ignored by ttl check. The cursor names are comma separated. Default is empty.

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: Policies

### backlogQuotaCheckEnabled
Enable backlog quota check. Enforces actions on topic when the quota is reached

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Policies

### backlogQuotaCheckIntervalInSeconds
How often to check for topics that have reached the quota. It only takes effects when `backlogQuotaCheckEnabled` is true

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Policies

### backlogQuotaDefaultLimitBytes
Default per-topic backlog quota limit by size, less than 0 means no limitation. default is -1. Increase it if you want to allow larger msg backlog

**Type**: `long`

**Default**: `-1`

**Dynamic**: `false`

**Category**: Policies

### backlogQuotaDefaultLimitGB
@deprecated - Use backlogQuotaDefaultLimitBytes instead.

**Type**: `double`

**Default**: `-1.0`

**Dynamic**: `false`

**Category**: Policies

### backlogQuotaDefaultLimitSecond
Default per-topic backlog quota limit by time in second, less than 0 means no limitation. default is -1. Increase it if you want to allow larger msg backlog

**Type**: `int`

**Default**: `-1`

**Dynamic**: `false`

**Category**: Policies

### backlogQuotaDefaultRetentionPolicy
Default backlog quota retention policy. Default is producer_request_hold

'producer_request_hold' Policy which holds producer's send request until theresource becomes available (or holding times out)
'producer_exception' Policy which throws javax.jms.ResourceAllocationException to the producer
'consumer_backlog_eviction' Policy which evicts the oldest message from the slowest consumer's backlog

**Type**: `org.apache.pulsar.common.policies.data.BacklogQuota.RetentionPolicy`

**Default**: `producer_request_hold`

**Dynamic**: `false`

**Category**: Policies

### brokerCloseInactiveTopicsEnabled
Enable closing (unloading from broker memory) of inactive topics without deleting their data.
When a topic is deemed inactive (no producers and no subscriptions), the broker will close the topic
instance, releasing in-memory resources such as the managed ledger cache, subscription state, and
per-topic metrics. The topic data in BookKeeper is preserved; clients will transparently reload the
topic on the next produce/consume.
This option is mutually exclusive with 'brokerDeleteInactiveTopicsEnabled': only one of the two may
be enabled at a time. It also requires 'brokerDeleteInactiveTopicsMode' to be
'delete_when_no_subscriptions'; with 'delete_when_subscriptions_caught_up' a topic is inactive as
soon as its subscriptions are caught up even while consumers are connected, so closing it would only
disconnect those consumers and immediately reload the topic. The broker fails to start on either
unsupported combination.
While enabled, this broker-level setting takes precedence over any namespace- or topic-level
'inactive_topic_policies.deleteWhileInactive': inactive topics are closed, never deleted.
The inactivity detection reuses 'brokerDeleteInactiveTopicsMode',
'brokerDeleteInactiveTopicsFrequencySeconds', and
'brokerDeleteInactiveTopicsMaxInactiveDurationSeconds'.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Policies

### brokerDeduplicationEnabled
Set the default behavior for message deduplication in the broker.

This can be overridden per-namespace. If enabled, broker will reject messages that were already stored in the topic

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Policies

### brokerDeduplicationEntriesInterval
Number of entries after which a dedup info snapshot is taken.

A bigger interval will lead to less snapshots being taken though it would increase the topic recovery time, when the entries published after the snapshot need to be replayed

**Type**: `int`

**Default**: `1000`

**Dynamic**: `false`

**Category**: Policies

### brokerDeduplicationMaxNumberOfProducers
Maximum number of producer information that it's going to be persisted for deduplication purposes

**Type**: `int`

**Default**: `10000`

**Dynamic**: `false`

**Category**: Policies

### brokerDeduplicationProducerInactivityTimeoutMinutes
Time of inactivity after which the broker will discard the deduplication information relative to a disconnected producer. Default is 6 hours.

**Type**: `int`

**Default**: `360`

**Dynamic**: `false`

**Category**: Policies

### brokerDeduplicationSnapshotFrequencyInSeconds
How often is the thread pool scheduled to check whether a snapshot needs to be taken.(disable with value 0)

**Type**: `int`

**Default**: `120`

**Dynamic**: `false`

**Category**: Policies

### brokerDeduplicationSnapshotIntervalSeconds
If this time interval is exceeded, a snapshot will be taken.It will run simultaneously with `brokerDeduplicationEntriesInterval`

**Type**: `java.lang.Integer`

**Default**: `120`

**Dynamic**: `false`

**Category**: Policies

### brokerDeleteInactivePartitionedTopicMetadataEnabled
Metadata of inactive partitioned topic will not be automatically cleaned up by default.
Note 1: If `allowAutoTopicCreation` and this option are enabled at the same time,
it may appear that a partitioned topic has just been deleted but is automatically created as a non-partitioned topic.
Note 2: Activating bidirectional geo-replication under global ZooKeeper configuration may lead to schema remnants and abnormal topic-level policies.
Note 3: Activating bidirectional geo-replication under global configuration ZooKeeper may lead to a consumption issue.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Policies

### brokerDeleteInactiveTopicsEnabled
Enable the deletion of inactive topics.
If only enable this option, will not clean the metadata of partitioned topic.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Policies

### brokerDeleteInactiveTopicsFrequencySeconds
How often to check for inactive topics

**Type**: `int`

**Default**: `60`

**Dynamic**: `true`

**Category**: Policies

### brokerDeleteInactiveTopicsMaxInactiveDurationSeconds
Max duration of topic inactivity in seconds, default is not present
If not present, 'brokerDeleteInactiveTopicsFrequencySeconds' will be used
Topics that are inactive for longer than this value will be deleted

**Type**: `java.lang.Integer`

**Default**: `null`

**Dynamic**: `true`

**Category**: Policies

### brokerDeleteInactiveTopicsMode
Set the inactive topic delete mode. Default is delete_when_no_subscriptions
'delete_when_no_subscriptions' mode only delete the topic which has no subscriptions and no active producers
'delete_when_subscriptions_caught_up' mode only delete the topic that all subscriptions has no backlogs(caught up) and no active producers/consumers

**Type**: `org.apache.pulsar.common.policies.data.InactiveTopicDeleteMode`

**Default**: `delete_when_no_subscriptions`

**Dynamic**: `true`

**Category**: Policies

### brokerMaxConnections
The maximum number of connections in the broker. If it exceeds, new connections are rejected.

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Policies

### brokerMaxConnectionsPerIp
The maximum number of connections per IP. If it exceeds, new connections are rejected.

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Policies

### brokerReplicationInactiveThresholdSeconds
Time in seconds that a persistent geo-replication replicator may stay idle before the broker disconnects its replication producer. A replicator is eligible only when it has no backlog and has not read entries for replication processing for longer than this threshold. Disconnecting only releases the idle producer; the replicator and its cursor remain available, and the producer is recreated automatically when new messages need to be replicated. Set this value to 0 or a negative value to disable idle-replicator disconnection. The check runs with the inactive-topic monitor, whose interval is brokerDeleteInactiveTopicsFrequencySeconds, and only when brokerDeleteInactiveTopicsEnabled is true. The default is 86400 seconds (24 hours).

**Type**: `int`

**Default**: `86400`

**Dynamic**: `true`

**Category**: Policies

### defaultNumberOfNamespaceBundles
When a namespace is created without specifying the number of bundles, this value will be used as the default.

Bundles are the unit of assignment of topics to brokers, so a namespace needs more bundles than there are brokers for its topics to spread across the cluster. Bundles can be split but never merged. Only bundles that have been looked up cost anything (an ownership entry, an entry in the load report and one unload step at broker shutdown); the unused bundles of a small namespace are free. Default is 32 since 5.0.0 (was 4).

**Type**: `int`

**Default**: `32`

**Dynamic**: `true`

**Category**: Policies

### defaultNumberOfSystemNamespaceBundles
Number of bundles for the pulsar/system namespace when the broker creates it (the extensible load manager creates it on start-up if it is missing) or when pulsar standalone creates it. The system namespace holds a small, fixed set of topics (the transaction coordinator partitions, the load balancer's internal topics and the resource usage topic), so it does not follow defaultNumberOfNamespaceBundles. A transaction coordinator is owned by whichever broker owns the bundle of its transaction_coordinator_assign partition, so the bundles decide how far the coordinators can spread: with the default 16 coordinators, 64 is the smallest number of bundles at which every coordinator hashes into its own bundle (16 bundles put them into 8), and bundles that never own a topic cost nothing. The initialize-cluster-metadata and initialize-transaction-coordinator-metadata tools create the namespace with their --system-namespace-bundle-number option, which has the same default.

**Type**: `int`

**Default**: `64`

**Dynamic**: `false`

**Category**: Policies

### defaultRetentionSizeInMB
Default retention size. 0 means retention is disabled. -1 means data is not removed by size quota

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Policies

### defaultRetentionTimeInMinutes
Default message retention time. 0 means retention is disabled. -1 means data is not removed by time quota

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Policies

### dispatchThrottlingOnBatchMessageEnabled
Apply dispatch rate limiting on batch message instead individual messages with in batch message. (Default is disabled)

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Policies

### dispatchThrottlingOnNonBacklogConsumerEnabled
Default dispatch-throttling is disabled for consumers which already caught-up with published messages and don't have backlog. This enables dispatch-throttling for  non-backlog consumers as well.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Policies

### dispatchThrottlingRatePerReplicatorInByte
Default number of message-bytes dispatching throttling-limit for every replicator in replication. 

Using a value of 0, is disabling replication message-byte dispatch-throttling

**Type**: `long`

**Default**: `0`

**Dynamic**: `true`

**Category**: Policies

### dispatchThrottlingRatePerReplicatorInMsg
Default number of message dispatching throttling-limit for every replicator in replication. 

Using a value of 0, is disabling replication message dispatch-throttling

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Policies

### dispatchThrottlingRatePerSubscriptionInByte
Default number of message-bytes dispatching throttling-limit for a subscription. 

Using a value of 0, is disabling default message-byte dispatch-throttling.

**Type**: `long`

**Default**: `0`

**Dynamic**: `true`

**Category**: Policies

### dispatchThrottlingRatePerSubscriptionInMsg
Default number of message dispatching throttling-limit for a subscription. 

Using a value of 0, is disabling default message dispatch-throttling.

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Policies

### dispatchThrottlingRatePerTopicInByte
Default number of message-bytes dispatching throttling-limit for every topic. 

Using a value of 0, is disabling default message-byte dispatch-throttling

**Type**: `long`

**Default**: `0`

**Dynamic**: `true`

**Category**: Policies

### dispatchThrottlingRatePerTopicInMsg
Default number of message dispatching throttling-limit for every topic. 

Using a value of 0, is disabling default message dispatch-throttling

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Policies

### dispatchThrottlingRateRelativeToPublishRate
Dispatch rate-limiting relative to publish rate. (Enabling flag will make broker to dynamically update dispatch-rate relatively to publish-rate: throttle-dispatch-rate = (publish-rate + configured dispatch-rate) 

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Policies

### dispatcherRetryBackoffInitialTimeInMs
On Shared and KeyShared subscriptions, if all available messages in the subscription are filtered out and not dispatched to any consumer, message dispatching will be rescheduled with a backoff delay. This parameter sets the initial backoff delay in milliseconds.

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Policies

### dispatcherRetryBackoffMaxTimeInMs
On Shared and KeyShared subscriptions, if all available messages in the subscription are filtered out and not dispatched to any consumer, message dispatching will be rescheduled with a backoff delay. This parameter sets the maximum backoff delay in milliseconds.

**Type**: `int`

**Default**: `10`

**Dynamic**: `false`

**Category**: Policies

### enableBrokerSideSubscriptionPatternEvaluation
Enables evaluating subscription pattern on broker side. Note: This config no longer controls watching topic list. Please use `enableBrokerTopicListWatcher` to control that behavior.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Policies

### enableBrokerTopicListWatcher
Enables watching topic add/remove events on broker side for subscription pattern evaluation.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Policies

### forceDeleteNamespaceAllowed
Allow forced deletion of namespaces. Default is false.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Policies

### forceDeleteTenantAllowed
Allow forced deletion of tenants. Default is false.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Policies

### isAllowAutoUpdateSchemaEnabled
Allow schema to be auto updated at broker level. User can override this by 'is_allow_auto_update_schema' of namespace policy. This is enabled by default.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Policies

### keySharedLookAheadMsgInReplayThresholdPerConsumer
For Key_Shared subscriptions, if messages cannot be dispatched to consumers due to a slow consumer or a blocked key hash (because of ordering constraints), the broker will continue reading more messages from the backlog and attempt to dispatch them to consumers until the number of replay messages reaches the calculated threshold.
Formula: threshold = min(keySharedLookAheadMsgInReplayThresholdPerConsumer * connected consumer count, keySharedLookAheadMsgInReplayThresholdPerSubscription).
Setting this value to 0 will disable the limit calculated per consumer.

**Type**: `int`

**Default**: `4000`

**Dynamic**: `true`

**Category**: Policies

### keySharedLookAheadMsgInReplayThresholdPerSubscription
For Key_Shared subscriptions, if messages cannot be dispatched to consumers due to a slow consumer or a blocked key hash (because of ordering constraints), the broker will continue reading more messages from the backlog and attempt to dispatch them to consumers until the number of replay messages reaches the calculated threshold.
Formula: threshold = min(keySharedLookAheadMsgInReplayThresholdPerConsumer * connected consumer count, keySharedLookAheadMsgInReplayThresholdPerSubscription).
Keep this value relatively low to increase the cache hit ratio for Key_Shared replay queue reads; it should also be less than 2 * managedLedgerMaxUnackedRangesToPersist.
However, with workloads that have low key cardinality (few distinct keys), a low value can leave some consumers idle, since the dispatcher pauses once this threshold is reached and stops reading new messages for the other consumers; increasing the value allows more messages to be in flight in such cases. Since the effective threshold is the minimum of the per-consumer and per-subscription limits, keySharedLookAheadMsgInReplayThresholdPerConsumer should also be increased, or set to 0 (disabled), in that case.
Setting this value to 0 will disable the limit calculated per subscription. Disabling it might result in the number of unacked ranges to persist exceeding managedLedgerMaxUnackedRangesToPersist, therefore disabling is not recommended.


**Type**: `int`

**Default**: `40000`

**Dynamic**: `true`

**Category**: Policies

### keySharedUnblockingIntervalMs
For Key_Shared subscriptions, when a blocked key hash gets unblocked, a redelivery will be attempted after a delay. This setting controls the delay. The reason to have the delay is to batch multiple unblocking events instead of triggering redelivery for each unblocking event.

**Type**: `long`

**Default**: `10`

**Dynamic**: `true`

**Category**: Policies

### maxConsumerMetadataSize
Maximum size of Consumer metadata

**Type**: `int`

**Default**: `1024`

**Dynamic**: `false`

**Category**: Policies

### maxNamespacesPerTenant
The maximum number of namespaces that each tenant can create.This configuration is not precise control, in a concurrent scenario, the threshold will be exceeded

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Policies

### maxPendingPublishRequestsPerConnection
Max pending publish requests per connection to avoid keeping large number of pending requests in memory. Default: 1000

**Type**: `int`

**Default**: `1000`

**Dynamic**: `false`

**Category**: Policies

### maxSecondsToClearTopicNameCache
A Specifies the minimum number of seconds that the topic name stays in memory, to avoid clear cache frequently when there are too many topics are in use.

**Type**: `int`

**Default**: `7200`

**Dynamic**: `false`

**Category**: Policies

### maxTopicsPerNamespace
Max number of topics allowed to be created in the namespace. When the topics reach the max topics of the namespace, the broker should reject the new topic request(include topic auto-created by the producer or consumer) until the number of connected consumers decrease.  Using a value of 0, is disabling maxTopicsPerNamespace-limit check.

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Policies

### maxUnackedMessagesPerBroker
Max number of unacknowledged messages allowed per broker. 

 Once this limit reaches, broker will stop dispatching messages to all shared subscription  which has higher number of unack messages until subscriptions start acknowledging messages  back and unack count reaches to `limit/2`. Using a value of 0, is disabling unackedMessage-limit check and broker doesn't block dispatchers

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Policies

### maxUnackedMessagesPerConsumer
Max number of unacknowledged messages allowed to receive messages by a consumer on a shared subscription.

 Broker will stop sending messages to consumer once, this limit reaches until consumer starts acknowledging messages back and unack count reaches to `maxUnackedMessagesPerConsumer/2`. Using a value of 0, it is disabling  unackedMessage-limit check and consumer can receive messages without any restriction

**Type**: `int`

**Default**: `50000`

**Dynamic**: `false`

**Category**: Policies

### maxUnackedMessagesPerSubscription
Max number of unacknowledged messages allowed per shared subscription. 

 Broker will stop dispatching messages to all consumers of the subscription once this  limit reaches until consumer starts acknowledging messages back and unack count reaches to `limit/2`. Using a value of 0, is disabling unackedMessage-limit check and dispatcher can dispatch messages without any restriction

**Type**: `int`

**Default**: `200000`

**Dynamic**: `false`

**Category**: Policies

### maxUnackedMessagesPerSubscriptionOnBrokerBlocked
Once broker reaches maxUnackedMessagesPerBroker limit, it blocks subscriptions which has higher  unacked messages than this percentage limit and subscription will not receive any new messages  until that subscription acks back `limit/2` messages

**Type**: `double`

**Default**: `0.16`

**Dynamic**: `false`

**Category**: Policies

### messageExpiryCheckIntervalInMinutes
How frequently to proactively check and purge expired messages

**Type**: `int`

**Default**: `5`

**Dynamic**: `false`

**Category**: Policies

### preciseTimeBasedBacklogQuotaCheck
Whether to enable precise time based backlog quota check. Enabling precise time based backlog quota check will cause broker to read first entry in backlog of the slowest cursor on a ledger which will mostly result in reading entry from BookKeeper's disk which can have negative impact on overall performance. Disabling precise time based backlog quota check will just use the timestamp indicating when a ledger was closed, which is of coarser granularity.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Policies

### pulsarChannelPauseReceivingCooldownMs
After the connection is recovered from a pause receiving state, the channel will be rate-limited for a time window to avoid overwhelming due to the backlog of requests. This parameter defines how long the rate limiting should last, in millis. Once the bytes that are waiting to be sent out reach the "pulsarChannelWriteBufferHighWaterMark"， the timer will be reset. Setting a negative value will disable the rate limiting.

**Type**: `int`

**Default**: `5000`

**Dynamic**: `false`

**Category**: Policies

### pulsarChannelPauseReceivingCooldownRateLimitPeriodMs
After the connection is recovered from a pause receiving state, the channel will be rate-limited for a period of time defined by pulsarChannelPauseReceivingCooldownMs to avoid overwhelming due to the backlog of requests. This parameter defines the period of the rate limiter in milliseconds. If the rate limit period is set to 1000, then the unit is requests per 1000 milliseconds. When it's 10, the unit is requests per every 10ms.

**Type**: `int`

**Default**: `10`

**Dynamic**: `false`

**Category**: Policies

### pulsarChannelPauseReceivingCooldownRateLimitPermits
After the connection is recovered from a pause receiving state, the channel will be rate-limited for a period of time to avoid overwhelming due to the backlog of requests. This parameter defines how many requests should be allowed in the rate limiting period.

**Type**: `int`

**Default**: `5`

**Dynamic**: `false`

**Category**: Policies

### pulsarChannelPauseReceivingRequestsIfUnwritable
If enabled, the broker will pause reading from the channel to deal with new request once the writer buffer is full, until it is changed to writable.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Policies

### pulsarChannelWriteBufferHighWaterMark
It relates to configuration "WriteBufferHighWaterMark" of Netty Channel Config. If the number of bytes queued in the write buffer exceeds this value, channel writable state will start to return "false".

**Type**: `int`

**Default**: `65536`

**Dynamic**: `false`

**Category**: Policies

### pulsarChannelWriteBufferLowWaterMark
It relates to configuration "WriteBufferLowWaterMark" of Netty Channel Config. If the number of bytes queued in the write buffer is smaller than this value, channel writable state will start to return "true".

**Type**: `int`

**Default**: `32768`

**Dynamic**: `false`

**Category**: Policies

### resourceUsageTransportClassName
Default policy for publishing usage reports to system topic is disabled.This enables publishing of usage reports

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `false`

**Category**: Policies

### resourceUsageTransportPublishIntervalInSecs
Interval (in seconds) for ResourceGroupService periodic tasks while resource groups are actively attached to tenants or namespaces. Periodic tasks start automatically when the first attachment is registered and stop automatically when no attachments remain. If a ResourceUsageTransportManager is configured (see resourceUsageTransportClassName), this interval also controls how frequently, usage reports are published for cross-broker coordination. Dynamic changes take effect at runtime and reschedule any running tasks.

**Type**: `int`

**Default**: `60`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicAutoScaleEnabled
Cluster-wide default for scalable-topic auto split/merge. When true, the controller leader automatically splits hot segments and merges cold ones, within the caps below. Can be overridden per-namespace and per-topic.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicAutoScaleIntervalSeconds
Cadence (seconds) of the controller's periodic traffic-driven auto split/merge evaluation. Consumer-count changes are handled event-driven and are not affected by this interval. Read when a controller wins leadership; not dynamic.

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Policies

### scalableTopicConsumerSessionGracePeriodSeconds
Grace period (seconds) the controller leader waits for a disconnected scalable-topic consumer to reconnect with the same consumer name before evicting its session and reassigning its segments to remaining consumers.

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Policies

### scalableTopicDrainPollIntervalSeconds
Initial and maximum intervals in seconds for polling sealed segments for a stream subscription. Specify two comma-separated positive 32-bit integers, initial <= maximum, for example 1,30. Shorter intervals can assign children sooner after their ancestors drain, but increase backlog queries from the controller to the segment owners. Jitter applies to both intervals. Requires a broker restart.

**Type**: `java.util.Optional`

**Default**: `Optional[2,900]`

**Dynamic**: `false`

**Category**: Policies

### scalableTopicEntryBucketBudget
Total entry-bucket budget per scalable topic. Entry-buckets are the unit of key-shared consumption parallelism within a segment, so this budget is how many consumers can share a single segment's keys. It is distributed across the topic's segments (each gets floor(budget / segmentCount), at least 1): a single-segment topic starts with the whole budget, and as the topic splits into more segments each segment settles toward 1 bucket (full batching).

**Type**: `int`

**Default**: `4`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicEntryBucketMaxPerSegment
Hard ceiling on a single segment's entry-bucket count (PIP-486). Bounds both the manual rebucket operation and the controller's auto rebucket-up; a segment's bucket count caps how many consumers can share it.

**Type**: `int`

**Default**: `1024`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicLoadReportIntervalSeconds
Interval (seconds) at which the segment-owning broker samples its segment topics to report load for auto split/merge. Read at broker start; not dynamic.

**Type**: `int`

**Default**: `10`

**Dynamic**: `false`

**Category**: Policies

### scalableTopicLoadReportRateChangeThreshold
Minimum relative change in any segment rate (e.g. 0.25 = 25%) since the last write that triggers a new load record. Keeps metadata write volume bounded; a steady-state segment writes once and goes quiet.
Note: the band is anchored at the last written value, not at the split/merge thresholds. A rate that settles within the band of the last record is never re-reported, so a segment can sustain up to this factor beyond a split/merge threshold without triggering — the cost of bounded write volume. Lower the threshold for tighter tracking at the price of more metadata writes.

**Type**: `double`

**Default**: `0.25`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicMaxDagDepth
Max number of merges allowed in a segment's lineage. Once a segment reaches this depth it stops being a merge candidate (load-driven splits are still allowed), bounding split/merge flip-flopping.

**Type**: `int`

**Default**: `10`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicMaxSegments
Hard ceiling on the number of active segments a scalable topic can be auto-scaled to. Splits stop firing once this is reached.

**Type**: `int`

**Default**: `64`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicMergeBytesRateInThreshold
Inbound bytes/second below which a segment counts as cold for merging.

**Type**: `long`

**Default**: `5000000`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicMergeBytesRateOutThreshold
Outbound bytes/second below which a segment counts as cold for merging.

**Type**: `long`

**Default**: `25000000`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicMergeCooldownSeconds
Minimum time (seconds) between automatic merges on a topic.

**Type**: `int`

**Default**: `300`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicMergeMsgRateInThreshold
Inbound messages/second below which a segment counts as cold for merging.

**Type**: `double`

**Default**: `1000.0`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicMergeMsgRateOutThreshold
Outbound messages/second below which a segment counts as cold for merging.

**Type**: `double`

**Default**: `5000.0`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicMergeWindowSeconds
How long (seconds) a segment must continuously stay below every merge threshold before it becomes merge-eligible.

**Type**: `int`

**Default**: `300`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicMinSegments
Hard floor on the number of active segments. Merges stop firing once this is reached.

**Type**: `int`

**Default**: `1`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicRebucketCooldownSeconds
Minimum time (seconds) between automatic entry-bucket rollovers (rebuckets) on a topic. Coalesces consumer-join bursts, like the split cooldown.

**Type**: `int`

**Default**: `60`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicSplitBytesRateInThreshold
Inbound bytes/second above which a segment is split.

**Type**: `long`

**Default**: `50000000`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicSplitBytesRateOutThreshold
Outbound bytes/second above which a segment is split.

**Type**: `long`

**Default**: `250000000`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicSplitCooldownSeconds
Minimum time (seconds) between automatic splits on a topic. Deliberately short — it only coalesces a burst of near-simultaneous triggers (e.g. a consumer group connecting at once).

**Type**: `int`

**Default**: `60`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicSplitMsgRateInThreshold
Inbound messages/second above which a segment is split.

**Type**: `double`

**Default**: `10000.0`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicSplitMsgRateOutThreshold
Outbound (dispatched) messages/second above which a segment is split.

**Type**: `double`

**Default**: `50000.0`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicSplitVsRebucketMinMsgRateInThreshold
PIP-486 segments-vs-buckets lever: on consumer-driven scale-up, split only if the busiest segment's inbound msg/s is at or above this floor; below it the controller grows the segment's entry-buckets instead (a low-throughput topic should not materialize physical segments just for consumer count). Checkpoint consumer groups drive splits only: they read whole segments, so more buckets would not serve them.

**Type**: `double`

**Default**: `1000.0`

**Dynamic**: `true`

**Category**: Policies

### scalableTopicsEnabled
Enables the scalable-topics V5 API on this broker. When disabled, the broker advertises supports_scalable_topics=false in CommandConnected feature flags, rejects scalable-topic commands and topic/segment lookups and loads, and does not start scalable-topic services or expose the scalable-topic admin API. Disable before migrating from 4.x to preserve the option to roll back without using scalable topics. Existing scalable-topic data is retained but inaccessible while disabled. Changing this setting requires a broker restart.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Policies

### subscribeRatePeriodPerConsumerInSecond
Rate period for {subscribeThrottlingRatePerConsumer}. Default is 30s.

**Type**: `int`

**Default**: `30`

**Dynamic**: `true`

**Category**: Policies

### subscribeThrottlingRatePerConsumer
Too many subscribe requests from a consumer can cause broker rewinding consumer cursors  and loading data from bookies, hence causing high network bandwidth usage When the positive value is set, broker will throttle the subscribe requests for one consumer. Otherwise, the throttling will be disabled. The default value of this setting is 0 - throttling is disabled.

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Policies

### subscriptionBacklogScanMaxEntries
Maximum number of entries to process while scanning a subscription to calculate the accurate backlog

**Type**: `long`

**Default**: `10000`

**Dynamic**: `false`

**Category**: Policies

### subscriptionBacklogScanMaxTimeMs
Maximum time to spend while scanning a subscription to calculate the accurate backlog

**Type**: `long`

**Default**: `120000`

**Dynamic**: `false`

**Category**: Policies

### subscriptionExpirationTimeMinutes
How long to delete inactive subscriptions from last consuming. When it is 0, inactive subscriptions are not deleted automatically

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Policies

### subscriptionExpiryCheckIntervalInMinutes
How frequently to proactively check and purge expired subscription

**Type**: `int`

**Default**: `5`

**Dynamic**: `false`

**Category**: Policies

### subscriptionKeySharedConsistentHashingReplicaPoints
On KeyShared subscriptions, number of points in the consistent-hashing ring. The higher the number, the more equal the assignment of keys to consumers

**Type**: `int`

**Default**: `100`

**Dynamic**: `false`

**Category**: Policies

### subscriptionKeySharedEnable
Enable Key_Shared subscription (default is enabled).
@deprecated - use subscriptionTypesEnabled instead.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Policies

### subscriptionKeySharedUseConsistentHashing
On KeyShared subscriptions, with default AUTO_SPLIT mode, use splitting ranges or consistent hashing to reassign keys to new consumers (default is consistent hashing)

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Policies

### subscriptionPatternMaxLength
Max length of subscription pattern

**Type**: `int`

**Default**: `50`

**Dynamic**: `true`

**Category**: Policies

### subscriptionRedeliveryTrackerEnabled
Enable subscription message redelivery tracker to send redelivery count to consumer (default is enabled)

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Policies

### subscriptionTypesEnabled
Enable subscription types (default is all type enabled)

**Type**: `java.util.Set`

**Default**: `[Failover, Shared, Key_Shared, Exclusive]`

**Dynamic**: `true`

**Category**: Policies

### topicNameCacheMaxCapacity
Max capacity of the topic name cache. -1 means unlimited cache; 0 means broker will clear all cache per maxSecondsToClearTopicNameCache, it does not mean broker will not cache TopicName.

**Type**: `int`

**Default**: `100000`

**Dynamic**: `true`

**Category**: Policies

### ttlDurationDefaultInSeconds
Default ttl for namespaces if ttl is not already configured at namespace policies. (disable default-ttl with value 0)

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Policies

### unblockStuckSubscriptionEnabled
Broker periodically checks if subscription is stuck and unblock if flag is enabled. (Default is disabled)

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Policies

### messagingProtocols
List of messaging protocols to load, which is a list of protocol names

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: Protocols

### protocolHandlerDirectory
The directory to locate messaging protocol handlers

**Type**: `java.lang.String`

**Default**: `./protocols`

**Dynamic**: `false`

**Category**: Protocols

### useSeparateThreadPoolForProtocolHandlers
Use a separate ThreadPool for each Protocol Handler

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Protocols

### brokerClientTlsEnabled
Enable TLS when talking with other brokers in the same cluster (admin operation) or different clusters (replication)

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Replication

### createTopicToRemoteClusterForReplication
Whether the internal replicator will trigger topic auto-creation on the remote cluster.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Replication

### replicationConnectionsPerBroker
Max number of connections to open for each broker in a remote cluster.

More connections host-to-host lead to better throughput over high-latency links

**Type**: `int`

**Default**: `16`

**Dynamic**: `false`

**Category**: Replication

### replicationMaxReadProcessingStepsPerTurn
Maximum read-processing steps per persistent replicator before yielding to the broker executor. A step initiates a read, processes a completed batch, or handles cancellation or rewind; it is not a message limit. Lower values improve fairness between tasks; higher values reduce scheduling overhead. Must be at least 1. Requires a broker restart.

**Type**: `int`

**Default**: `64`

**Dynamic**: `false`

**Category**: Replication

### replicationMetricsEnabled
Enable replication metrics

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Replication

### replicationPolicyCheckDurationSeconds
Duration to check replication policy to avoid replicator inconsistency due to missing ZooKeeper watch (disable with value 0)

**Type**: `int`

**Default**: `600`

**Dynamic**: `false`

**Category**: Replication

### replicationProducerQueueSize
Replicator producer queue size. When dynamically modified, it only takes effect for the newly added replicators

**Type**: `int`

**Default**: `1000`

**Dynamic**: `true`

**Category**: Replication

### replicatorPrefix
replicator prefix used for replicator producer name and cursor name

**Type**: `java.lang.String`

**Default**: `pulsar.repl`

**Dynamic**: `false`

**Category**: Replication

### inflightSaslContextExpiryMs
how often the broker expires the inflight SASL context.

**Type**: `long`

**Default**: `30000`

**Dynamic**: `false`

**Category**: SASL Authentication Provider

### kinitCommand
kerberos kinit command.

**Type**: `java.lang.String`

**Default**: `/usr/bin/kinit`

**Dynamic**: `false`

**Category**: SASL Authentication Provider

### maxInflightSaslContext
Maximum number of inflight sasl context.

**Type**: `long`

**Default**: `50000`

**Dynamic**: `false`

**Category**: SASL Authentication Provider

### saslJaasClientAllowedIds
This is a regexp, which limits the range of possible ids which can connect to the Broker using SASL.
 Default value is: ".*pulsar.*", so only clients whose id contains 'pulsar' are allowed to connect.

**Type**: `java.lang.String`

**Default**: `.*pulsar.*`

**Dynamic**: `false`

**Category**: SASL Authentication Provider

### saslJaasServerRoleTokenSignerSecretPath
Path to file containing the secret to be used to SaslRoleTokenSigner
The secret can be specified like:
saslJaasServerRoleTokenSignerSecretPath=file:///my/saslRoleTokenSignerSecret.key.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: SASL Authentication Provider

### saslJaasServerSectionName
Service Principal, for login context name. Default value is "PulsarBroker".

**Type**: `java.lang.String`

**Default**: `PulsarBroker`

**Dynamic**: `false`

**Category**: SASL Authentication Provider

### isSchemaValidationEnforced
Enforce schema validation on following cases:

 - if a producer without a schema attempts to produce to a topic with schema, the producer will be
   failed to connect. PLEASE be carefully on using this, since non-java clients don't support schema.
   if you enable this setting, it will cause non-java clients failed to produce.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Schema

### schemaCompatibilityStrategy
The schema compatibility strategy in broker level

**Type**: `org.apache.pulsar.common.policies.data.SchemaCompatibilityStrategy`

**Default**: `FULL`

**Dynamic**: `false`

**Category**: Schema

### schemaJsonAllowLegacyJacksonFormat
Whether to allow legacy Jackson JsonSchema format for SchemaType.JSON schema definitions. When false (default), only valid Apache Avro schema format is accepted for SchemaType.JSON, consistent with what the consumer side requires. When true, the pre-2.1 backward-compatible behavior is preserved for deployments that still have topics with legacy-format schemas. See PIP-464 for details.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Schema

### schemaRegistryCompatibilityCheckers
The compatibility checker classes used by the schema registry. For opt-in PROTOBUF_NATIVE field checks, replace ProtobufNativeSchemaCompatibilityCheck with org.apache.pulsar.broker.service.schema.ProtobufNativeSchemaAdvancedCompatibilityCheck. Configure only one PROTOBUF_NATIVE checker and use the same selection on all brokers that can own a topic. Changes require a broker restart. Review retained history and consumer schemas before activation: reconnecting consumers can be rejected, even with an unchanged schema, when another selected historical version is incompatible or unsupported. A configured checker that cannot be instantiated fails broker startup. Restore the default entry before downgrading broker binaries. Advanced checks allow up to 100,000 work units per historical version and direction, with a lower limit for smaller descriptor graphs. Even a compatible optional-field addition under BACKWARD can exceed the cap for a flat message around 14,500 fields or a referenced enum around 16,700 values; the threshold depends on the descriptor graph. Check representative large schemas in staging before activation; the cap is not configurable.

**Type**: `java.util.Set`

**Default**: `[org.apache.pulsar.broker.service.schema.ExternalSchemaCompatibilityCheck, org.apache.pulsar.broker.service.schema.ProtobufNativeSchemaCompatibilityCheck, org.apache.pulsar.broker.service.schema.JsonSchemaCompatibilityCheck, org.apache.pulsar.broker.service.schema.AvroSchemaCompatibilityCheck]`

**Dynamic**: `false`

**Category**: Schema

### schemaRegistryStorageClassName
The schema storage implementation used by this broker

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.service.schema.BookkeeperSchemaStorageFactory`

**Dynamic**: `false`

**Category**: Schema

### systemTopicSchemaCompatibilityStrategy
The schema compatibility strategy to use for system topics

**Type**: `org.apache.pulsar.common.policies.data.SchemaCompatibilityStrategy`

**Default**: `ALWAYS_COMPATIBLE`

**Dynamic**: `false`

**Category**: Schema

### acknowledgmentAtBatchIndexLevelEnabled
Whether to enable the acknowledge of batch local index

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Server

### advertisedAddress
Hostname or IP advertised to clients for the internal listener. Combined with the *Port properties it forms the internal listener's advertised URLs (e.g. `pulsar://<advertisedAddress\>:<brokerServicePort\>`). If not set, defaults to `InetAddress.getLocalHost().getCanonicalHostName()`.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

### advertisedListeners
Declares additional advertised listeners — typically external listeners that complement the internal one.
 Format: comma-separated `<listener_name\>:<scheme\>://<host\>:<port\>` entries. Supported schemes: `pulsar`, `pulsar+ssl`, `http`, `https`. A listener name may be repeated to declare multiple schemes for the same listener.
 The internal listener is auto-configured from `advertisedAddress` plus the *Port properties (`brokerServicePort` / `brokerServicePortTls` / `webServicePort` / `webServicePortTls`) so it does not need an entry here. URLs declared here under `internalListenerName` do override that auto-configured listener, but this is not recommended because it can route cluster-internal traffic through an external endpoint (for example, an external load balancer).
 Legacy fallback: when `internalListenerName` is left blank, the first listener parsed from this property is used as the internal listener (so in that case its entry here is required).

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

### allowAclChangesOnNonExistentTopics
Opt-out of topic-existence check when setting permissions

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### allowOverrideEntryFilters
Whether allow topic level entry filters policies overrides broker configuration.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Server

### authenticationRoleLoggingAnonymizer
Defines how the broker will anonymize the role and originalAuthRole before logging. Possible values are: NONE (no anonymization), REDACTED (replaces with '[REDACTED]'), hash:SHA256 (hashes using SHA-256), and hash:MD5 (hashes using MD5). Default is NONE.

**Type**: `java.lang.String`

**Default**: `NONE`

**Dynamic**: `false`

**Category**: Server

### bindAddress
Local network interface IP for the internal listener's port bindings. Use a specific local IP to bind to a single interface, or `0.0.0.0` to bind on all interfaces. Default is `0.0.0.0`.

**Type**: `java.lang.String`

**Default**: `0.0.0.0`

**Dynamic**: `false`

**Category**: Server

### bindAddresses
Per-listener socket bindings.
 The internal listener's bindings are derived automatically from `bindAddress` plus the port properties (`brokerServicePort` / `brokerServicePortTls` / `webServicePort` / `webServicePortTls`) and do not need to be repeated here.
 PIP-95 smart listener selection routes a connection to the listener whose port it arrived on. For the Pulsar binary protocol (`pulsar` / `pulsar+ssl`) this is optional — clients can also pass an explicit `listenerName`. For the HTTP/HTTPS Admin API (`http` / `https`) it is the only routing mechanism, so every HTTP/HTTPS advertised listener reachable from outside the cluster needs a dedicated entry here on a unique port. This lets a layer-4 TCP load balancer serve the Admin API directly per listener, without an HTTP reverse proxy.
 Format: comma-separated `<listener_name\>:<scheme\>://<ip\>:<port\>` entries. Supported schemes: `pulsar`, `pulsar+ssl`, `http`, `https`. The `<ip\>` part selects which local network interface the port binds to: use a specific local IP, or `0.0.0.0` to bind on all interfaces. A local hostname is also accepted but not recommended.
 Each `ip:port` may be bound by exactly one (listener, scheme) pair. An entry that exactly matches the auto-derived internal-listener binding is tolerated; assigning the same `ip:port` to a different listener or scheme fails validation.
 Port `0` (OS-assigned ephemeral port) is supported only for the internal listener.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

### bootstrapNamespaces
A comma-separated list of namespaces to bootstrap

**Type**: `java.util.List`

**Default**: `[]`

**Dynamic**: `false`

**Category**: Server

### brokerEntryMetadataInterceptors
List of interceptors for entry metadata.

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: Server

### brokerEntryPayloadProcessors
List of interceptors for payload processing.

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: Server

### brokerInterceptors
List of broker interceptor to load, which is a list of broker interceptor names

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: Server

### brokerInterceptorsDirectory
The directory to locate broker interceptors

**Type**: `java.lang.String`

**Default**: `./interceptors`

**Dynamic**: `false`

**Category**: Server

### brokerPublisherThrottlingMaxByteRate
Max Rate(in 1 seconds) of Byte allowed to publish for a broker when broker publish rate limiting enabled. (Disable byte rate limit with value 0)

**Type**: `long`

**Default**: `0`

**Dynamic**: `true`

**Category**: Server

### brokerPublisherThrottlingMaxMessageRate
Max Rate(in 1 seconds) of Message allowed to publish for a broker when broker publish rate limiting enabled. (Disable message rate limit with value 0)

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Server

### brokerServiceCompactionMonitorIntervalInSeconds
Interval between checks to see if topics with compaction policies need to be compacted

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Server

### brokerServiceCompactionPhaseOneLoopTimeInSeconds
Timeout for each read request in the compaction phase one loop, If the execution time of one single message read operation exceeds this time, the compaction will not proceed.

**Type**: `long`

**Default**: `30`

**Dynamic**: `false`

**Category**: Server

### brokerServiceCompactionThresholdInBytes
The estimated backlog size is greater than this threshold, compression will be triggered.
Using a value of 0, is disabling compression check.

**Type**: `long`

**Default**: `0`

**Dynamic**: `false`

**Category**: Server

### brokerServicePort
Port for the Pulsar binary protocol of the internal listener. The same port number is used both for the local socket binding (with `bindAddress`) and for the advertised URL (with `advertisedAddress`), so no entry in `advertisedListeners` or `bindAddresses` is required for the internal listener. Default is 6650.

**Type**: `java.util.Optional`

**Default**: `Optional[6650]`

**Dynamic**: `false`

**Category**: Server

### brokerServicePortTls
Port for the Pulsar binary protocol TLS endpoint of the internal listener. Used both for the local socket binding and the advertised URL. By default TLS is disabled.

**Type**: `java.util.Optional`

**Default**: `Optional.empty`

**Dynamic**: `false`

**Category**: Server

### brokerShutdownTimeoutMs
Time to wait for broker graceful shutdown. After this time elapses, the process will be killed

**Type**: `long`

**Default**: `60000`

**Dynamic**: `true`

**Category**: Server

### clientLibraryVersionCheckEnabled
Enable check for minimum allowed client library version

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Server

### clusterMigrationAutoResourceCreation
Flag to start cluster migration for topic only after creating all topic's resources such as tenant, namespaces, subscriptions at new green cluster. (Default disabled).

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### clusterMigrationCheckDurationSeconds
Interval between checks to see if cluster is migrated and marks topic migrated  if cluster is marked migrated. Disable with value 0. (Default disabled).

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Server

### compactionServiceFactoryClassName
The class name of the factory that implements the topic compaction service.

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.compaction.PulsarCompactionServiceFactory`

**Dynamic**: `false`

**Category**: Server

### configurationMetadataStoreUrl
The metadata store URL for the configuration data. If empty, we fall back to use metadataStoreUrl

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

### configurationMetadataSyncEventTopic
Event topic to sync configuration-metadata between separate pulsar clusters on different cloud platforms.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `true`

**Category**: Server

### configurationStoreConfigPath
Configuration file path for configuration metadata store.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

### connectionLivenessCheckTimeoutMillis
Timeout for connection liveness check used to check liveness of possible consumer or producer duplicates. Helps prevent ProducerFencedException with exclusive producer, ConsumerAssignException with range conflict for Key Shared with sticky hash ranges or ConsumerBusyException in the case of an exclusive consumer. Set to 0 to disable connection liveness check.

**Type**: `long`

**Default**: `5000`

**Dynamic**: `false`

**Category**: Server

### delayedDeliveryAssumeOrderedDeliveryTimes
Allow the in-memory delayed delivery tracker to pause cursor reads after detecting ordered delivery times in a lookahead window. Default is false. Enable only when applications guarantee non-decreasing delivery times for all messages on the broker, including future publications. An immediate message must not follow a message scheduled in the future. The broker cannot verify the delivery times of unread messages. When disabled, the broker scans and tracks the delayed backlog, which can increase memory and read I/O. Enabling this option restores the legacy fixed-delay read-pause behavior. Requires a broker restart.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### delayedDeliveryEnabled
Whether to enable the delayed delivery for messages.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Server

### delayedDeliveryFixedDelayDetectionLookahead
Size of the lookahead window to use when detecting if all the messages in the topic have a fixed delay for InMemoryDelayedDeliveryTracker (the default DelayedDeliverTracker). Default is 50,000. Setting the lookahead window to 0 will disable the logic to handle fixed delays in messages in a different way. A positive value only enables read pauses when delayedDeliveryAssumeOrderedDeliveryTimes is true.

**Type**: `long`

**Default**: `50000`

**Dynamic**: `false`

**Category**: Server

### delayedDeliveryMaxDelayInMillis
The max allowed delay for delayed delivery (in milliseconds). If the broker receives a message which exceeds this max delay, then it will return an error to the producer. The default value is 0 which means there is no limit on the max delivery delay.

**Type**: `long`

**Default**: `0`

**Dynamic**: `false`

**Category**: Server

### delayedDeliveryMaxIndexesPerBucketSnapshotSegment
The max number of delayed message index in per bucket snapshot segment, -1 means no limitation, after reaching the max number limitation, the snapshot segment will be cut off.

**Type**: `int`

**Default**: `5000`

**Dynamic**: `false`

**Category**: Server

### delayedDeliveryMaxNumBuckets
The max number of delayed message index bucket, after reaching the max buckets limitation, the adjacent buckets will be merged.(disable with value -1)

**Type**: `int`

**Default**: `-1`

**Dynamic**: `false`

**Category**: Server

### delayedDeliveryMaxTimeStepPerBucketSnapshotSegmentSeconds
The delayed message index time step(in seconds) in per bucket snapshot segment, after reaching the max time step limitation, the snapshot segment will be cut off.

**Type**: `int`

**Default**: `300`

**Dynamic**: `false`

**Category**: Server

### delayedDeliveryMinIndexCountPerBucket
The delayed message index bucket min index count. When the index count of the current bucket is more than this value and all message indexes of current ledger have already been added to the tracker we will seal the bucket.

**Type**: `long`

**Default**: `50000`

**Dynamic**: `false`

**Category**: Server

### delayedDeliveryTickTimeMillis
Control the tick time for when retrying on delayed delivery, affecting the accuracy of the delivery time compared to the scheduled time. Default is 1 second. Note that this time is used to configure the HashedWheelTimer's tick time.

**Type**: `long`

**Default**: `1000`

**Dynamic**: `false`

**Category**: Server

### delayedDeliveryTrackerFactoryClassName
Class name of the delayed delivery tracker factory.
The org.apache.pulsar.broker.delayed.BucketDelayedDeliveryTrackerFactory uses buckets
only for durable subscriptions. Non-durable subscriptions keep the entire delayed message
index in memory, so a large backlog can increase broker heap usage.


**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.delayed.InMemoryDelayedDeliveryTrackerFactory`

**Dynamic**: `false`

**Category**: Server

### dispatchRateLimiterFactoryClassName
The class name of the factory that creates DispatchRateLimiter implementations. Current options are org.apache.pulsar.broker.service.persistent.DispatchRateLimiterFactoryAsyncTokenBucket (default, PIP-322 implementation) org.apache.pulsar.broker.service.persistent.DispatchRateLimiterFactoryClassic (legacy implementation)

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.service.persistent.DispatchRateLimiterFactoryAsyncTokenBucket`

**Dynamic**: `false`

**Category**: Server

### dispatchThrottlingForFilteredEntriesEnabled
Whether the broker should count filtered entries in dispatch rate limit calculations. When disabled, only messages sent to a consumer count towards a dispatch rate limit at the broker, topic, and subscription level. When enabled, messages filtered out due to entry filter logic are counted towards each relevant rate limit.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### dispatchThrottlingRateInByte
Default bytes per second dispatch throttling-limit for whole broker. Using a value of 0, is disabling default message-byte dispatch-throttling

**Type**: `long`

**Default**: `0`

**Dynamic**: `true`

**Category**: Server

### dispatchThrottlingRateInMsg
Default messages per second dispatch throttling-limit for whole broker. Using a value of 0, is disabling default message-byte dispatch-throttling

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Server

### dispatcherDispatchMessagesInSubscriptionThread
Dispatch messages and execute broker side filters in a per-subscription thread

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Server

### dispatcherEntryFilterRescheduledMessageDelay
Time in milliseconds to delay the new delivery of a message when an EntryFilter returns RESCHEDULE.

**Type**: `int`

**Default**: `1000`

**Dynamic**: `true`

**Category**: Server

### dispatcherMaxReadBatchSize
Max number of entries to read from bookkeeper. By default it is 500 entries.

**Type**: `int`

**Default**: `500`

**Dynamic**: `true`

**Category**: Server

### dispatcherMaxReadSizeBytes
Max size in bytes of entries to read from bookkeeper. By default it is 5MB.

**Type**: `int`

**Default**: `5242880`

**Dynamic**: `true`

**Category**: Server

### dispatcherMaxReplayPriorityDurationInMillis
The maximum duration, in milliseconds, for which replay reads (redeliveries and due delayed messages) retain priority over normal reads. When this duration elapses while entries are waiting to be read, the dispatcher yields one scheduling round to a normal read and restarts the timer. Replays stay queued and get priority again afterwards, so a redelivery storm cannot starve fresh entries. 0 (default) disables the bound and preserves strict replay priority. Set a positive value, for example 100, where a redelivery storm can starve fresh entries.

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Server

### dispatcherMaxRoundRobinBatchSize
Max number of entries to dispatch for a shared subscription. By default it is 20 entries.

**Type**: `int`

**Default**: `20`

**Dynamic**: `true`

**Category**: Server

### dispatcherMinReadBatchSize
Min number of entries to read from bookkeeper. By default it is 1 entries.When there is an error occurred on reading entries from bookkeeper, the broker will backoff the batch size to this minimum number.

**Type**: `int`

**Default**: `1`

**Dynamic**: `true`

**Category**: Server

### dispatcherReadFailureBackoffInitialTimeInMs
The read failure backoff initial time in milliseconds. By default it is 15s.

**Type**: `int`

**Default**: `15000`

**Dynamic**: `true`

**Category**: Server

### dispatcherReadFailureBackoffMandatoryStopTimeInMs
The read failure backoff mandatory stop time in milliseconds. By default it is 0s.

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Server

### dispatcherReadFailureBackoffMaxTimeInMs
The read failure backoff max time in milliseconds. By default it is 60s.

**Type**: `int`

**Default**: `60000`

**Dynamic**: `true`

**Category**: Server

### enableBusyWait
Option to enable busy-wait settings. Default is false. WARNING: This option will enable spin-waiting on executors and IO threads in order to reduce latency during context switches. The spinning will consume 100% CPU even when the broker is not doing any work. It is recommended to reduce the number of IO threads and BK client threads to only have few CPU cores busy.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### enableNonPersistentTopics
Enable broker to load non-persistent topics

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Server

### enablePersistentTopics
Enable broker to load persistent topics

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Server

### enableReplicatedSubscriptions
Enable tracking of replicated subscriptions state across clusters.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Server

### enableRunBookieAutoRecoveryTogether
Enable to run bookie autorecovery along with broker

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### enableRunBookieTogether
Enable to run bookie along with broker

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### enableShadowTopics
Enable shadow topic creation, loading and replication. Requires a broker restart.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### encryptionRequireOnProducer
Enforce producer to publish encrypted messages.(default disable).

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### entryFilterNames
 Class name of pluggable entry filter that decides whether the entry needs to be filtered.You can use this class to decide which entries can be sent to consumers.Multiple names need to be separated by commas.

**Type**: `java.util.List`

**Default**: `[]`

**Dynamic**: `true`

**Category**: Server

### entryFiltersDirectory
 The directory for all the entry filter implementations.

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `true`

**Category**: Server

### exposingBrokerEntryMetadataToClientEnabled
Enable or disable exposing broker entry metadata to client.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### failureDomainsEnabled
Enable cluster's failure-domain which can distribute brokers into logical region

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Server

### haProxyProtocolEnabled
Enable or disable the proxy protocol. If true, the real IP addresses of consumers and producers can be obtained when getting topic statistics data.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### httpServerAcceptQueueSize
Capacity for accept queue in the HTTP server Default is set to 8192.

**Type**: `int`

**Default**: `8192`

**Dynamic**: `false`

**Category**: Server

### httpServerGzipCompressionExcludedPaths
Gzip compression is enabled by default. Specific paths can be excluded from compression.
There are 2 syntaxes supported, Servlet url-pattern based, and Regex based.
If the spec starts with '^' the spec is assumed to be a regex based path spec and will match with normal Java regex rules.
If the spec starts with '/' then spec is assumed to be a Servlet url-pattern rules path spec for either an exact match or prefix based match.
If the spec starts with '*.' then spec is assumed to be a Servlet url-pattern rules path spec for a suffix based match.
All other syntaxes are unsupported.
Disable all compression with ^.* or ^.*$

**Type**: `java.util.List`

**Default**: `[]`

**Dynamic**: `false`

**Category**: Server

### httpServerThreadPoolQueueSize
Capacity for thread pool queue in the HTTP server Default is set to 8192.

**Type**: `int`

**Default**: `8192`

**Dynamic**: `false`

**Category**: Server

### inProgressRequestFrameMemoryLimitEnabled
Plaintext request allocator memory accounting. TRACKING samples pinned and reserved bytes. ENABLED also pauses socket reads under global memory pressure when maxMessagePublishBufferSizeInMB is positive and at most 60% of Netty's direct memory limit. Changing mode requires a broker restart.

**Type**: `org.apache.pulsar.broker.ServiceConfiguration.RequestFrameMemoryMode`

**Default**: `DISABLED`

**Dynamic**: `false`

**Category**: Server

### internalListenerName
Name of the listener used for cluster-internal broker-to-broker communication (lookup redirects, admin forwarding to owner or leader broker). Defaults to `internal`.
 When set (the default), the internal listener is auto-configured from `advertisedAddress` plus the *Port properties. The internal listener must advertise addresses reachable from other brokers in the same cluster; avoid overriding its URLs in `advertisedListeners` to point at an external load balancer because that would route cluster-internal traffic outside the cluster. For external clients, declare a separate non-internal listener in `advertisedListeners` instead. The default name `internal` also keeps the port-derived internal listener distinct from any user-declared listener names.
 Setting this to an empty string restores the legacy fallback: the first listener parsed from `advertisedListeners` is used as the internal listener.

**Type**: `java.lang.String`

**Default**: `internal`

**Dynamic**: `false`

**Category**: Server

### isDelayedDeliveryDeliverAtTimeStrict
Whether the deliverAt time is strictly followed. When false (default), messages may be sent to consumers before the deliverAt time by as much as the tickTimeMillis. This can reduce the overhead on the broker of maintaining the delayed index for a potentially very short time period. When true, messages will not be sent to consumer until the deliverAt time has passed, and they may be as late as the deliverAt time plus the tickTimeMillis for the topic plus the delayedDeliveryTickTimeMillis.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### keepAliveIntervalSeconds
How often to check pulsar connection is still alive

**Type**: `int`

**Default**: `30`

**Dynamic**: `false`

**Category**: Server

### lazyCursorRecovery
Whether to recover cursors lazily when trying to recover a managed ledger backing a persistent topic. It can improve write availability of topics.
The caveat is now when recovered ledger is ready to write we're not sure if all old consumers last mark delete position can be recovered or not.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### lookupPropertyPrefix
The properties whose name starts with this prefix will be uploaded to the metadata store for  the topic lookup

**Type**: `java.lang.String`

**Default**: `lookup.`

**Dynamic**: `false`

**Category**: Server

### maxConcurrentHttpRequests
Max concurrent web requests

**Type**: `int`

**Default**: `1024`

**Dynamic**: `false`

**Category**: Server

### maxConcurrentLookupRequest
Max number of concurrent lookup request broker allows to throttle heavy incoming lookup traffic

**Type**: `int`

**Default**: `50000`

**Dynamic**: `true`

**Category**: Server

### maxConcurrentNonPersistentMessagePerConnection
Max concurrent non-persistent message can be processed per connection

**Type**: `int`

**Default**: `1000`

**Dynamic**: `false`

**Category**: Server

### maxConcurrentTopicLoadRequest
Max number of concurrent topic loading request broker allows to control number of zk-operations

**Type**: `int`

**Default**: `5000`

**Dynamic**: `true`

**Category**: Server

### maxConsumersPerSubscription
Max number of consumers allowed to connect to subscription. 

Once this limit reaches, Broker will reject new consumers until the number of connected consumers decrease. Using a value of 0, is disabling maxConsumersPerSubscription-limit check.

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Server

### maxConsumersPerTopic
Max number of consumers allowed to connect to topic. 

Once this limit reaches, Broker will reject new consumers until the number of connected consumers decrease. Using a value of 0, is disabling maxConsumersPerTopic-limit check.

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Server

### maxHttpServerConnections
Maximum number of inbound http connections. (0 to disable limiting)

**Type**: `int`

**Default**: `2048`

**Dynamic**: `false`

**Category**: Server

### maxMessagePublishBufferSizeInMB
Max memory size for broker handling messages sending from producers.

 If the processing message size exceed this value, broker will stop read data from the connection. The processing messages means messages are sends to broker but broker have not send response to client, usually waiting to write to bookies.

 It's shared across all the topics running in the same broker.

 Use -1 to disable the memory limitation. Default is 1/2 of direct memory.



**Type**: `int`

**Default**: `989`

**Dynamic**: `true`

**Category**: Server

### maxMessageSize
Max size of messages.

**Type**: `int`

**Default**: `5242880`

**Dynamic**: `false`

**Category**: Server

### maxMessageUncompressedSize
Max uncompressed size of a message payload that the broker decompresses, for example when returning messages through the admin API or when compacting a topic. A compressed message whose uncompressed size is larger is rejected. The limit is never lower than maxMessageSize: a lower value is raised to it, so a message the broker accepts is not rejected because of this setting. Setting this to 0 or a negative value disables the limit.

**Type**: `int`

**Default**: `268435456`

**Dynamic**: `false`

**Category**: Server

### maxNumPartitionsPerPartitionedTopic
The number of partitions per partitioned topic.
If try to create or update partitioned topics by exceeded number of partitions, then fail.
Use 0 or negative number to disable the check.

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Server

### maxProducersPerTopic
Max number of producers allowed to connect to topic. 

Once this limit reaches, Broker will reject new producers until the number of connected producers decrease. Using a value of 0, is disabling maxProducersPerTopic-limit check.

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Server

### maxPublishRatePerTopicInBytes
Max Rate(in 1 seconds) of Byte allowed to publish for a topic when topic publish rate limiting enabled. (Disable byte rate limit with value 0)

**Type**: `long`

**Default**: `0`

**Dynamic**: `true`

**Category**: Server

### maxPublishRatePerTopicInMessages
Max Rate(in 1 seconds) of Message allowed to publish for a topic when topic publish rate limiting enabled. (Disable byte rate limit with value 0)

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Server

### maxSameAddressConsumersPerTopic
Max number of consumers with the same IP address allowed to connect to topic. 

Once this limit reaches, Broker will reject new consumers until the number of connected consumers with the same IP address decrease. Using a value of 0, is disabling maxSameAddressConsumersPerTopic-limit check.

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Server

### maxSameAddressProducersPerTopic
Max number of producers with the same IP address allowed to connect to topic. 

Once this limit reaches, Broker will reject new producers until the number of connected producers with the same IP address decrease. Using a value of 0, is disabling maxSameAddressProducersPerTopic-limit check.

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Server

### maxSubscriptionsPerTopic
Max number of subscriptions allowed to subscribe to topic. 

Once this limit reaches,  broker will reject new subscription until the number of subscribed subscriptions decrease.
 Using a value of 0, is disabling maxSubscriptionsPerTopic limit check.

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Server

### maxTenants
The maximum number of tenants that each pulsar cluster can create.This configuration is not precise control, in a concurrent scenario, the threshold will be exceeded.

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Server

### maxTopicListInFlightDirectMemSizeMB
Maximum direct memory for inflight topic list responses (MB).
Default: 100 MB (network buffers for serialized responses)

**Type**: `int`

**Default**: `100`

**Dynamic**: `false`

**Category**: Server

### maxTopicListInFlightDirectMemSizePermitsAcquireQueueSize
Maximum queue size for direct memory permit requests.
Default: 10000 (prevent unbounded queueing)

**Type**: `int`

**Default**: `10000`

**Dynamic**: `false`

**Category**: Server

### maxTopicListInFlightDirectMemSizePermitsAcquireTimeoutMillis
Timeout for acquiring direct memory permits (milliseconds).
Default: 25000 (25 seconds)

**Type**: `int`

**Default**: `25000`

**Dynamic**: `false`

**Category**: Server

### maxTopicListInFlightHeapMemSizeMB
Maximum heap memory for inflight topic list operations (MB).
Default: 100 MB (supports ~1M topic names assuming 100 bytes each)

**Type**: `int`

**Default**: `100`

**Dynamic**: `false`

**Category**: Server

### maxTopicListInFlightHeapMemSizePermitsAcquireQueueSize
Maximum queue size for heap memory permit requests.
Default: 10000 (prevent unbounded queueing)

**Type**: `int`

**Default**: `10000`

**Dynamic**: `false`

**Category**: Server

### maxTopicListInFlightHeapMemSizePermitsAcquireTimeoutMillis
Timeout for acquiring heap memory permits (milliseconds).
Default: 25000 (25 seconds)

**Type**: `int`

**Default**: `25000`

**Dynamic**: `false`

**Category**: Server

### metadataStoreAllowReadOnlyOperations
Is metadata store read-only operations.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### metadataStoreBatchingEnabled
Whether we should enable metadata operations batching

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Server

### metadataStoreBatchingMaxDelayMillis
Maximum delay to impose on batching grouping

**Type**: `int`

**Default**: `5`

**Dynamic**: `false`

**Category**: Server

### metadataStoreBatchingMaxOperations
Maximum number of operations to include in a singular batch. With ZooKeeper 3.9.7 or later, a read batch larger than the multiRead.maxOps setting of the ZooKeeper server, which is 1000 by default, is rejected, and the broker splits and retries it. To avoid these extra requests, raise that setting first when raising this value.

**Type**: `int`

**Default**: `1000`

**Dynamic**: `false`

**Category**: Server

### metadataStoreBatchingMaxSizeKb
Maximum size of a batch

**Type**: `int`

**Default**: `128`

**Dynamic**: `false`

**Category**: Server

### metadataStoreCacheExpirySeconds
Metadata store cache expiry time in seconds.

**Type**: `int`

**Default**: `300`

**Dynamic**: `false`

**Category**: Server

### metadataStoreConfigPath
Configuration file path for local metadata store.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

### metadataStoreOperationTimeoutSeconds
Metadata store operation timeout in seconds.

**Type**: `int`

**Default**: `30`

**Dynamic**: `false`

**Category**: Server

### metadataStoreSerDesThreads
The number of threads used for serializing and deserializing data to and from the metadata store

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Server

### metadataStoreSessionTimeoutMillis
Metadata store session timeout in milliseconds.

**Type**: `long`

**Default**: `30000`

**Dynamic**: `false`

**Category**: Server

### metadataStoreUrl
The metadata store URL. 
 Examples: 
  * zk:my-zk-1:2181,my-zk-2:2181,my-zk-3:2181
  * my-zk-1:2181,my-zk-2:2181,my-zk-3:2181 (will default to ZooKeeper when the schema is not specified)
  * zk:my-zk-1:2181,my-zk-2:2181,my-zk-3:2181/my-chroot-path (to add a ZK chroot path)


**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

### metadataSyncEventTopic
Event topic to sync metadata between separate pulsar clusters on different cloud platforms.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `true`

**Category**: Server

### numAcceptorThreads
Number of threads to use for Netty Acceptor. Default is set to `1`

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Server

### numExecutorThreadPoolSize
Number of threads to use for pulsar broker service. The executor in thread pool will do basic broker operation like load/unload bundle, update managedLedgerConfig, update topic/subscription/replicator message dispatch rate, do leader election etc. Default is set to 20 

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Server

### numHttpServerThreads
Number of threads to use for HTTP requests processing Default is set to `2 * Runtime.getRuntime().availableProcessors()`

**Type**: `int`

**Default**: `8`

**Dynamic**: `false`

**Category**: Server

### numIOThreads
Number of threads to use for Netty IO. Default is set to half the available processors, but no fewer than 8 unless that exceeds twice the available processors: `Math.min(2 * n, Math.max(8, n / 2))` for n available processors. Increase it when the busiest pulsar-io thread stays busy and consumers' backlogs grow

**Type**: `int`

**Default**: `2`

**Dynamic**: `false`

**Category**: Server

### numOrderedExecutorThreads
Number of threads to use for orderedExecutor. The ordered executor is used to operate with zookeeper, such as init zookeeper client, get namespace policies from zookeeper etc. It also used to split bundle. Default is 8

**Type**: `int`

**Default**: `8`

**Dynamic**: `false`

**Category**: Server

### preciseDispatcherFlowControl
Precise dispatcher flow control according to history message number of each entry

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Server

### preferLaterVersions
If true, (and ModularLoadManagerImpl is being used), the load manager will attempt to use only brokers running the latest software version (to minimize impact to bundles)

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Server

### pulsarResourcesExtendedClassName
The class name of the PulsarResourcesExtended implementation. This class must implement org.apache.pulsar.broker.PulsarResourcesExtended.

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.DefaultPulsarResourcesExtended`

**Dynamic**: `false`

**Category**: Server

### replicatedSubscriptionsSnapshotFrequencyMillis
Frequency of snapshots for replicated subscriptions tracking.

**Type**: `int`

**Default**: `1000`

**Dynamic**: `false`

**Category**: Server

### replicatedSubscriptionsSnapshotMaxCachedPerSubscription
Max number of snapshot to be cached per subscription.

**Type**: `int`

**Default**: `30`

**Dynamic**: `false`

**Category**: Server

### replicatedSubscriptionsSnapshotTimeoutSeconds
Timeout for building a consistent snapshot for tracking replicated subscriptions state. 

**Type**: `int`

**Default**: `30`

**Dynamic**: `false`

**Category**: Server

### replicationStartAt
The position that replication task start at, it can be set to earliest or latest (default).

**Type**: `java.lang.String`

**Default**: `latest`

**Dynamic**: `true`

**Category**: Server

### retentionCheckIntervalInSeconds
Minimum time in seconds between round starts for consumed ledger trimming and cursor ledger rollover checks. The broker submits checks for at most one persistent topic every 20 ms, so a round can take longer than this interval. Set to 0 or a negative value to disable periodic checks.

**Type**: `int`

**Default**: `120`

**Dynamic**: `false`

**Category**: Server

### skipBrokerShutdownOnOOM
Flag to skip broker shutdown when broker handles Out of memory error. The flag does not stop the JVM exit of -Dpulsar.allocator.exit_on_oom=true, which bin/pulsar sets. To keep the broker running after such an error, also add -Dpulsar.allocator.exit_on_oom=false to PULSAR_EXTRA_OPTS.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Server

### statusFilePath
Path for the file used to determine the rotation status for the broker when responding to service discovery health checks

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

### strictBookieAffinityEnabled
Enable or disable strict bookie affinity.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### strictlyVerifySubscriptionName
If 'strictSubscriptionNameVerification' is true, the new subscription name can only contain (a-zA-Z_0-9) and these special chars -=:.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Server

### systemTopicEnabled
Enable or disable system topic.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Server

### topicCompactionRetainNullKey
Whether retain null-key message during topic compaction.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### topicFencingTimeoutSeconds
If a topic remains fenced for this number of seconds, it will be closed forcefully.
 If it is set to 0 or a negative number, the fenced topic will not be closed.

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Server

### topicLevelPoliciesEnabled
Enable or disable topic level policies, topic level policies depends on the system topic, please enable the system topic first.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Server

### topicLoadTimeoutSeconds
Amount of seconds to timeout when loading a topic. In situations with many geo-replicated clusters, this may need raised.

**Type**: `long`

**Default**: `60`

**Dynamic**: `true`

**Category**: Server

### topicOrderedExecutorThreadNum
Number of worker threads to serve topic ordered executor

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Server

### topicPoliciesCacheInitTimeoutSeconds
Amount of seconds to timeout initializing the topic policies cache of a namespace (reading the namespace's __change_events system topic to the end). Topic loading waits for this initialization, so if the system-topic reader gets stuck (for example after __change_events is unloaded and the reconnected reader stops making progress), this bounds the wait: the broker fails the initialization, closes the stuck reader and clears the cached state so that loading the namespace's topics can be retried with a fresh reader instead of hanging until the broker is restarted. The same timeout bounds how long a topic policy update, or a topic deletion that deletes the topic's policies, waits for the reader to read its event back: when it expires, the operation fails and the broker replaces the stalled reader. The event that the operation wrote is not rolled back; it takes effect once the replacement reader has read it. Set to 0 or a negative value to disable the timeout (not recommended).

**Type**: `long`

**Default**: `60`

**Dynamic**: `true`

**Category**: Server

### topicPoliciesServiceClassName
The class name of the topic policies service. There are 2 built-in implementations:
1. "org.apache.pulsar.broker.service.SystemTopicBasedTopicPoliciesService" (default)
  It stores a topic's policies in the `__change_events` topic. If `systemTopicEnabled` is false,
  the topic policies will just be disabled
2. "org.apache.pulsar.broker.service.MetadataStoreTopicPoliciesService"
  It stores a topic's policies in the metadata store. If `systemTopicEnabled` is true and the
  topic's namespace has a `__change_events` topic, the policies will still be stored in the
  `__change_events` topic for backward compatibility.


**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.service.SystemTopicBasedTopicPoliciesService`

**Dynamic**: `false`

**Category**: Server

### topicPolicyListenerReplayEnabled
When enabled, all registered topic-policy listeners in a namespace are re-notified with the current topic policies after the namespace's topic-policy cache finishes its initial load. Topics load and apply their own policies when they are loaded, so this broadcast is normally redundant; it is only needed for custom plugins that register TopicPolicyListeners and depend on it for backwards compatibility. Disabled by default. Whatever this setting says, the listeners of a namespace are re-notified once when the broker, while it serves the namespace, has closed the namespace's __change_events reader and reads the topic again with a new one, for example after the reader stopped delivering (see topicPoliciesCacheInitTimeoutSeconds), because the topics that are already loaded missed the events that no reader delivered.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### topicsPatternRegexImplementation
The regular expression implementation to use for topic pattern matching. 
RE2J_WITH_JDK_FALLBACK is the default. It uses the RE2J implementation and falls back to the JDK implementation for backwards compatibility reasons when the pattern compilation fails with the RE2/j library.
RE2J is more performant but does not support all regex features (e.g. negative lookaheads). 
JDK uses the standard Java regex implementation which supports all features but can be slower.
Bad or malicious regex patterns requiring extensive backtracing could cause high resource usage with RE2J_WITH_JDK_FALLBACK or JDK implementations.

**Type**: `org.apache.pulsar.common.topics.TopicsPattern.RegexImplementation`

**Default**: `RE2J_WITH_JDK_FALLBACK`

**Dynamic**: `true`

**Category**: Server

### transactionLogBatchedWriteEnabled
Provide a mechanism allowing the Transaction Log Store to aggregate multiple records into a batched record and persist into a single BK entry. This will make Pulsar transactions work more efficiently, aka batched log. see: https://github.com/apache/pulsar/issues/15370. Default false

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Server

### transactionLogBatchedWriteMaxDelayInMillis
If enabled the feature that transaction log batch, this attribute means maximum wait time(in millis) for the first record in a batch, default 1 millisecond.

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Server

### transactionLogBatchedWriteMaxRecords
If enabled the feature that transaction log batch, this attribute means maximum log records count in a batch, default 512.

**Type**: `int`

**Default**: `512`

**Dynamic**: `false`

**Category**: Server

### transactionLogBatchedWriteMaxSize
If enabled the feature that transaction log batch, this attribute means bytes size in a batch, default 4m.

**Type**: `int`

**Default**: `4194304`

**Dynamic**: `false`

**Category**: Server

### transactionPendingAckBatchedWriteEnabled
Provide a mechanism allowing the transaction pending ack Log Store to aggregate multiple records into a batched record and persist into a single BK entry. This will make Pulsar transactions work more efficiently, aka batched log. see: https://github.com/apache/pulsar/issues/15370. Default false.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Server

### transactionPendingAckBatchedWriteMaxDelayInMillis
If enabled the feature that transaction pending ack log batch, this attribute means maximum wait time(in millis) for the first record in a batch, default 1 millisecond.

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Server

### transactionPendingAckBatchedWriteMaxRecords
If enabled the feature that transaction log batch, this attribute means maximum log records count in a batch, default 512.

**Type**: `int`

**Default**: `512`

**Dynamic**: `false`

**Category**: Server

### transactionPendingAckBatchedWriteMaxSize
If enabled the feature that transaction pending ack log batch, this attribute means bytes size in a batch, default 4m.

**Type**: `int`

**Default**: `4194304`

**Dynamic**: `false`

**Category**: Server

### webServiceHaProxyProtocolEnabled
Enable or disable the use of HA proxy protocol for resolving the client IP for http/https requests. Default is false.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### webServiceLogDetailedAddresses
Add detailed client/remote and server/local addresses and ports to http/https request logging.
Defaults to true when either webServiceHaProxyProtocolEnabled or webServiceTrustXForwardedFor is enabled.

**Type**: `java.lang.Boolean`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

### webServicePort
Port for the HTTP admin/REST endpoint of the internal listener. Used both for the local socket binding and the advertised URL.

**Type**: `java.util.Optional`

**Default**: `Optional[8080]`

**Dynamic**: `false`

**Category**: Server

### webServicePortTls
Port for the HTTPS admin/REST endpoint of the internal listener. Used both for the local socket binding and the advertised URL. By default TLS is disabled.

**Type**: `java.util.Optional`

**Default**: `Optional.empty`

**Dynamic**: `false`

**Category**: Server

### webServiceTlsProvider
Specify the TLS provider for the web service: SunJSSE, Conscrypt and etc.
This names a JSSE (SSLContext) security provider for the Jetty-based web service, which has
no native TLS engine, so Netty engine values (JDK, OPENSSL, OPENSSL_REFCNT) are not valid
provider names here. Leave unset (the default) to use Conscrypt when it is available on
this platform, else the JVM's default provider; a configured name is pinned and startup
fails if it cannot be resolved. Conscrypt ships native libraries for x86_64 and, since
2.6.1, aarch64 — but not for every platform, which is why the default falls back instead of
failing where it cannot load; pinning it explicitly there does fail.

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `false`

**Category**: Server

### webServiceTrustXForwardedFor
Trust X-Forwarded-For header for resolving the client IP for http/https requests.
Default is false.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### bookkeeperClientAuthenticationParameters
Parameters for bookkeeper auth plugin

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientAuthenticationParametersName
BookKeeper auth plugin implementation specifics parameters name and values

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientAuthenticationPlugin
Authentication plugin to use when connecting to bookies

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientEnforceMinNumRacksPerWriteQuorum
Enforces rack-aware bookie selection policy to pick bookies from 'bookkeeperClientMinNumRacksPerWriteQuorum' racks for  a writeQuorum. 

If BK can't find bookie then it would throw BKNotEnoughBookiesException instead of picking random one.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientExposeStatsToPrometheus
whether expose managed ledger client stats to prometheus

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientGetBookieInfoIntervalSeconds
Set the interval to periodically check bookie info

**Type**: `int`

**Default**: `86400`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientGetBookieInfoRetryIntervalSeconds
Set the interval to retry a failed bookie info lookup

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientHealthCheckEnabled
Enable bookies health check. 

 Bookies that have more than the configured number of failure within the interval will be quarantined for some time. During this period, new ledgers won't be created on these bookies

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientHealthCheckErrorThresholdPerInterval
Bookies health check error threshold per check interval

**Type**: `long`

**Default**: `5`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientHealthCheckIntervalSeconds
Bookies health check interval in seconds

**Type**: `long`

**Default**: `60`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientHealthCheckQuarantineTimeInSeconds
Bookie health check quarantined time in seconds

**Type**: `long`

**Default**: `1800`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientIsolationGroups
Enable bookie isolation by specifying a list of bookie groups to choose from. 

Any bookie outside the specified groups will not be used by the broker

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientLimitStatsLogging
whether limit per_channel_bookie_client metrics of bookkeeper client stats

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientMinNumRacksPerWriteQuorum
Minimum number of racks per write quorum. 

BK rack-aware bookie selection policy will try to get bookies from at least 'bookkeeperClientMinNumRacksPerWriteQuorum' racks for a write quorum.

**Type**: `int`

**Default**: `2`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientNumIoThreads
Number of BookKeeper client IO threads. Default is 4. Unless enableBusyWait is true, increase it when the busiest bookkeeper-io thread stays busy. Only used when bookkeeperClientSeparatedIoThreadsEnabled is true

**Type**: `int`

**Default**: `4`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientNumWorkerThreads
Number of BookKeeper client worker threads. Default is Runtime.getRuntime().availableProcessors()

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientQuarantineRatio
bookie quarantine ratio to avoid all clients quarantine the high pressure bookie servers at the same time

**Type**: `double`

**Default**: `1.0`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientRackawarePolicyEnabled
Enable rack-aware bookie selection policy. 

BK will chose bookies from different racks when forming a new bookie ensemble

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientRegionawarePolicyEnabled
Enable region-aware bookie selection policy. 

BK will chose bookies from different regions and racks when forming a new bookie ensemble

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientReorderReadSequenceEnabled
Enable/disable reordering read sequence on reading entries

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientSecondaryIsolationGroups
Enable bookie secondary-isolation group if bookkeeperClientIsolationGroups doesn't have enough bookie available.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientSeparatedIoThreadsEnabled
Use separated IO threads for BookKeeper client. Default is true, which will use dedicated BookKeeper IO threads

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientSpeculativeReadTimeoutInMillis
Speculative reads are initiated if a read request doesn't complete within a certain time Using a value of 0, is disabling the speculative reads

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientThrottleValue
Throttle value for bookkeeper client

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperClientTimeoutInSeconds
Timeout for BK add / read operations

**Type**: `long`

**Default**: `30`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperDiskWeightBasedPlacementEnabled
Enable/disable disk weight based placement. Default is false

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperEnableStickyReads
Enable/disable having read operations for a ledger to be sticky to a single bookie.
If this flag is enabled, the client will use one single bookie (by preference) to read all entries for a ledger.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperExplicitLacIntervalInMills
Set the interval to check the need for sending an explicit LAC

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperMetadataServiceUri
Metadata service uri that bookkeeper is used for loading corresponding metadata driver and resolving its metadata service location

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperNumberOfChannelsPerBookie
Number of channels per bookie

**Type**: `int`

**Default**: `16`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperTLSCertificateFilePath
Path for the TLS certificate file

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperTLSClientAuthentication
Enable tls authentication with bookie

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperTLSKeyFilePath
Path for the TLS private key file

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperTLSKeyFileType
Supported type: PEM, JKS, PKCS12. Default value: PEM

**Type**: `java.lang.String`

**Default**: `PEM`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperTLSKeyStorePasswordPath
Path to file containing keystore password, if the client keystore is password protected.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperTLSProviderFactoryClass
Set the client security provider factory class name. Default: org.apache.bookkeeper.tls.TLSContextFactory

**Type**: `java.lang.String`

**Default**: `org.apache.bookkeeper.tls.TLSContextFactory`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperTLSTrustCertTypes
Supported type: PEM, JKS, PKCS12. Default value: PEM

**Type**: `java.lang.String`

**Default**: `PEM`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperTLSTrustCertsFilePath
Path for the trusted TLS certificate file

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperTLSTrustStorePasswordPath
Path to file containing truststore password, if the client truststore is password protected.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperTlsCertFilesRefreshDurationSeconds
Tls cert refresh duration at bookKeeper-client in seconds (0 to disable check)

**Type**: `int`

**Default**: `300`

**Dynamic**: `false`

**Category**: Storage (BookKeeper)

### bookkeeperUseV2WireProtocol
Use older Bookkeeper wire protocol with bookie

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Storage (BookKeeper)

### managedLedgerOffloadAutoTriggerSizeThresholdBytes
The number of bytes before triggering automatic offload to long term storage

**Type**: `long`

**Default**: `-1`

**Dynamic**: `false`

**Category**: Storage (Ledger Offloading)

### managedLedgerOffloadDeletionLagMs
Delay between a ledger being successfully offloaded to long term storage, and the ledger being deleted from bookkeeper

**Type**: `long`

**Default**: `14400000`

**Dynamic**: `false`

**Category**: Storage (Ledger Offloading)

### managedLedgerOffloadDriver
Driver to use to offload old data to long term storage

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (Ledger Offloading)

### managedLedgerOffloadFlowPermitsPerSecond
The number of bytes permitted per second to read from bookies for offloading on this broker. A non-positive value disables offload read throttling.

**Type**: `long`

**Default**: `-1`

**Dynamic**: `false`

**Category**: Storage (Ledger Offloading)

### managedLedgerOffloadMaxThreads
Maximum number of thread pool threads for ledger offloading

**Type**: `int`

**Default**: `2`

**Dynamic**: `false`

**Category**: Storage (Ledger Offloading)

### managedLedgerOffloadPrefetchRounds
Maximum prefetch rounds for ledger reading for offloading

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Storage (Ledger Offloading)

### managedLedgerOffloadReadThreads
Maximum number of thread pool threads for offloaded ledger reading

**Type**: `int`

**Default**: `2`

**Dynamic**: `false`

**Category**: Storage (Ledger Offloading)

### managedLedgerOffloadStorageCheckTimeoutSeconds
Timeout in seconds for the asynchronous offload storage check at broker startup. Supported drivers check access by writing and deleting a temporary object. Failures are logged without failing startup. Set to 0 to disable the check.

**Type**: `int`

**Default**: `30`

**Dynamic**: `false`

**Category**: Storage (Ledger Offloading)

### managedLedgerOffloadThresholdInSeconds
The threshold to triggering automatic offload to long term storage

**Type**: `long`

**Default**: `-1`

**Dynamic**: `false`

**Category**: Storage (Ledger Offloading)

### narExtractionDirectory
The directory where nar packages are extracted. Default is java.io.tmpdir. Outside of Kubernetes, OS cleanup of /tmp (for example, by systemd-tmpfiles) can delete extracted files while the broker is running, which causes ClassNotFoundException or NoClassDefFoundError errors. In that case, set this to a dedicated directory that isn't cleaned up automatically.

**Type**: `java.lang.String`

**Default**: `/tmp`

**Dynamic**: `false`

**Category**: Storage (Ledger Offloading)

### offloadersDirectory
The directory to locate offloaders

**Type**: `java.lang.String`

**Default**: `./offloaders`

**Dynamic**: `false`

**Category**: Storage (Ledger Offloading)

### triggerOffloadOnTopicLoad
Trigger offload on topic load or not. Default is false

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Storage (Ledger Offloading)

### allowAutoSubscriptionCreation
Allow automated creation of subscriptions if set to true (default value).

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### allowAutoTopicCreation
Allow automated creation of topics if set to true (default value).

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### allowAutoTopicCreationType
The type of topic that is allowed to be automatically created.(partitioned/non-partitioned)

**Type**: `org.apache.pulsar.common.policies.data.TopicType`

**Default**: `non-partitioned`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### autoSkipNonRecoverableData
Skip reading non-recoverable/unreadable data-ledger under managed-ledger's list.

 It helps when data-ledgers gets corrupted at bookkeeper and managed-cursor is stuck at that ledger.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### cacheEvictionByExpectedReadCount
Evicting cache data by expected read count. Expected read count is calculated by the number of active cursors with a read position that is behind the position of the cached entry. This setting will override the cacheEvictionByMarkDeletedPosition setting.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### cacheEvictionByMarkDeletedPosition
Evicting cache data by the slowest markDeletedPosition (true) or slowest read position (false).This setting is ignored when cacheEvictionByExpectedReadCount is true.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### defaultNumPartitions
The number of partitioned topics that is allowed to be automatically created if allowAutoTopicCreationType is partitioned.

**Type**: `int`

**Default**: `1`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### dispatcherPauseOnAckStatePersistentEnabled
After enabling this feature, Pulsar will stop delivery messages to clients if the cursor metadata is too large to persist, it will help to reduce the duplicates caused by the ack state that can not be fully persistent. Default false.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedCursorInfoCompressionThresholdInBytes
ManagedCursorInfo compression size threshold (bytes), only compress metadata when origin size more then this value.
0 means compression will always apply.


**Type**: `long`

**Default**: `16384`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedCursorInfoCompressionType
ManagedCursorInfo compression type, option values (NONE, LZ4, ZLIB, ZSTD, SNAPPY). 
If value is NONE, then save the ManagedCursorInfo bytes data directly.

**Type**: `java.lang.String`

**Default**: `LZ4`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerAddEntryHandoverMaxBatchBytesSize
Maximum total entry size in bytes of a batch of add entry requests handed over to the managed ledger's executor thread. This keeps a ledger with large entries from occupying the executor thread for as long as a full batch of managedLedgerAddEntryHandoverMaxBatchItems adds would, which would delay add completions, reads and cursor notifications for the ledgers that share the thread. An entry larger than this runs in a batch of its own. Set to 0 to limit batches only by their number of adds. Updates apply to managed ledgers opened after the change; ledgers that are already open keep the value they opened with.

**Type**: `long`

**Default**: `5242880`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerAddEntryHandoverMaxBatchItems
Maximum number of add entry requests handed over to the managed ledger's executor thread in one batch. Publishing threads queue adds for the ledger's executor, which takes them over in batches of up to this many adds and processes each batch before other tasks on that thread can run. A batch also stops before taking an entry that would exceed managedLedgerAddEntryHandoverMaxBatchBytesSize bytes. A larger value reduces scheduling overhead and contention between publishing threads under high publish rates, but keeps the executor thread occupied for longer per batch, which can delay add completions, reads and cursor notifications for the ledgers that share the thread. A smaller value favors those tasks over add throughput. Set to 0 or 1 to disable batching, so that each add is handed over to the executor as a task of its own. Updates apply to managed ledgers opened after the change; ledgers that are already open keep the value they opened with.

**Type**: `int`

**Default**: `1024`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerAddEntryTimeoutSeconds
Add entry timeout when broker tries to publish message to bookkeeper.(0 to disable it)

**Type**: `long`

**Default**: `0`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerBatchReadEnabled
Enable the BookKeeper batch read API when reading entries from bookkeeper: a single RPC fetches multiple entries, reducing network overhead for sequential reads. Batch read requires the v2 wire protocol (bookkeeperUseV2WireProtocol) and BookKeeper's own batch read flag (bookkeeper_batchReadEnabled), checked on the BookKeeper client when a topic is loaded: regular reads are used otherwise, as well as for striped ledgers (where managedLedgerDefaultEnsembleSize differs from managedLedgerDefaultWriteQuorum) and for bookies without batch read support. Each batch read request is bounded by the size limit of the dispatcher read that triggered it (e.g. dispatcherMaxReadSizeBytes) and by the BookKeeper client's max frame size (maxMessageSize plus padding); a read needing more data is split into sequential batch read requests. Entries read this way are copied when inserted in the entry cache.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerCacheCopyEntries
Whether we should make a copy of the entry payloads when inserting in cache. Without a copy, a cached entry keeps the buffer that it was received in allocated
while it stays in the cache. That is a buffer of the Netty connection that the entry arrived on, from
a client or from a bookie, such as a receive buffer or one that the TLS handler or the frame decoder
allocated, and it can be much larger than the entry. The cache size limit counts only
the entry's own size, so size-based eviction doesn't bound that memory, and
managedLedgerCacheEvictionExtendTTLOfEntriesWithRemainingExpectedReadsMaxTimes extends how long it
stays allocated. Dynamic updates apply to subsequent cache insertions; existing cached entries keep their original buffers and are not cleared.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerCacheEvictionExtendTTLOfEntriesWithRemainingExpectedReadsMaxTimes
Maximum number of times the cache can extend
the TTL of an entry that has remaining expected reads.
Only takes effect when cacheEvictionByExpectedReadCount is enabled.
This helps optimize cache efficiency for scenarios like:
- Key_Shared subscription replays
- Catch-up reads for lagging consumers
- Consumers temporarily falling behind the tail
Entries with remaining expected reads will have their TTL extended up to this many times
before being eligible for eviction. The TTL will be extended by
managedLedgerCacheEvictionTimeThresholdMillis each time. When the cache needs memory, size-based
eviction overrides this protection after requeuing an entry at most once per eviction pass. Both this
protection and the one of managedLedgerCacheEvictionExtendTTLOfRecentlyAccessed apply only in a
pass's first cycle through the cache's entries; after it, the pass removes entries in their order in
the queue. Entries added while a pass is running are past its first cycle, so that pass doesn't
requeue them.
Without managedLedgerCacheCopyEntries, a cached entry keeps the larger buffer that it was received in
allocated while its time to live is extended, so consider enabling copying before raising this value.
Default is 5.

**Type**: `int`

**Default**: `5`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerCacheEvictionExtendTTLOfRecentlyAccessed
Controls whether recently accessed entries in the managed ledger cache should have their lifetime extended before cache eviction.
When enabled:
 - During eviction check, if an entry has been accessed since the last check, its expiration time will be extended by managedLedgerCacheEvictionTimeThresholdMillis
 - Makes the cache behave like a Least Recently Used (LRU) cache by keeping frequently accessed entries longer
 - Helps optimize performance for frequently accessed entries while still allowing old unused entries to be evicted
 - Minimum eviction time is 2x managedLedgerCacheEvictionTimeThresholdMillis
When disabled:
 - Cache behaves more like a FIFO queue with time-based and size-based eviction
 - Minimum eviction time is managedLedgerCacheEvictionTimeThresholdMillis
Default is false, to avoid extending cache retention for entries that have already been read.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerCacheEvictionFrequency
Configure the cache eviction frequency for the managed ledger cache.

**Type**: `double`

**Default**: `0.0`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerCacheEvictionIntervalMs
Configure the cache eviction interval in milliseconds for the managed ledger cache, default is 10ms

**Type**: `long`

**Default**: `10`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerCacheEvictionTimeThresholdMillis
Controls time-to-live (TTL) for entries in the managed ledger (broker) cache.
The TTL can be extended in two ways:
1. When cacheEvictionByExpectedReadCount is enabled: TTL is extended for entries with remaining
expected reads. The maximum number of extensions is controlled by
managedLedgerCacheEvictionExtendTTLOfEntriesWithRemainingExpectedReadsMaxTimes.
2. When cacheEvictionExtendTTLOfRecentlyAccessed is enabled: TTL is extended for entries
accessed since the last expiration check.
Default value is 1000ms.

**Type**: `long`

**Default**: `1000`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerCacheEvictionWatermark
Threshold to which bring down the cache level when eviction is triggered

**Type**: `double`

**Default**: `0.9`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerCacheSizeMB
Amount of memory to use for caching data payload in managed ledger. 

This memory is allocated from JVM direct memory and it's shared across all the topics running in the same broker. By default, uses 1/5th of available direct memory

**Type**: `int`

**Default**: `395`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerContinueCachingAddedEntriesAfterLastActiveCursorLeavesMillis
This setting configures the duration of continuing to cache added entries while there are no active cursors, when the last active cursor has left or immediately after initialization when the persistent topic and the managed ledger gets loaded. This setting is ignored unless cacheEvictionByExpectedReadCount is enabled.The default value is 2 * managedLedgerCacheEvictionTimeThresholdMillis.

**Type**: `java.lang.Long`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerCursorBackloggedThreshold
Configure the threshold (in number of entries) from where a cursor should be considered 'backlogged' and thus should be set as inactive.
Set to -1 to disable this behavior.
This setting has no effect when cacheEvictionByExpectedReadCount is enabled.

**Type**: `long`

**Default**: `1000`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerCursorMaxEntriesPerLedger
Max number of entries to append to a cursor ledger

**Type**: `int`

**Default**: `50000`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerCursorPositionFlushSeconds
How frequently to flush the cursor positions that were accumulated due to rate limiting. (seconds). Default is 60 seconds

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerCursorResetLedgerCloseTimestampMaxClockSkewMillis
When resetting a subscription by timestamp, the broker will use the ledger closing timestamp metadata to determine the range of ledgers to search for the message where the subscription position is reset to.  Since by default, the search condition is based on the message publish time provided by the  client at the publish time, there will be some clock skew between the ledger closing timestamp  metadata and the publish time. This configuration is used to set the max clock skew between the ledger closing timestamp and the message publish time for finding the range of ledgers to open for searching. The default value is 60000 milliseconds (60 seconds). When set to -1, the broker will not use the ledger closing timestamp metadata to determine the range of ledgers to search for the message.

**Type**: `int`

**Default**: `60000`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerCursorRolloverTimeInSeconds
Max time before triggering a rollover on a cursor ledger

**Type**: `int`

**Default**: `14400`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerDataReadPriority
Read priority when ledgers exists in both bookkeeper and the second layer storage.

**Type**: `java.lang.String`

**Default**: `tiered-storage-first`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerDefaultAckQuorum
Ack quorum (Qa) size, Number of guaranteed copies (acks to wait for before a write is considered completed)

**Type**: `int`

**Default**: `2`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerDefaultEnsembleSize
Ensemble (E) size, Number of bookies to use for storing entries in a ledger.
Please notice that sticky reads enabled by bookkeeperEnableStickyReads=true aren’t used  unless ensemble size (E) equals write quorum (Qw) size.

**Type**: `int`

**Default**: `2`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerDefaultMarkDeleteRateLimit
Rate limit the amount of writes per second generated by consumer acking the messages

**Type**: `double`

**Default**: `1.0`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerDefaultWriteQuorum
Write quorum (Qw) size, Replication factor for storing entries (messages) in a ledger.

**Type**: `int`

**Default**: `2`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerDeleteMaxConcurrentRequests
Max number of concurrent requests for deleting ledgers at broker level

**Type**: `int`

**Default**: `1000`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerDigestType
Default type of checksum to use when writing to BookKeeper. 

Default is `CRC32C`. Other possible options are `CRC32`, `MAC` or `DUMMY` (no checksum).

**Type**: `org.apache.bookkeeper.client.api.DigestType`

**Default**: `CRC32C`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerForceRecovery
Skip managed ledger failure to forcefully recover managed ledger.

 A cursor whose cursor ledger fails to open or read is rewound to the mark-delete position last saved in the cursor metadata, so the messages acknowledged after it are delivered again. A last data ledger whose recovery fails, even because bookies are only down temporarily, is skipped, so its messages are lost; it is left in BookKeeper. Pending ack replay records a skip through the recovery boundary for missing data or a ledger that stays unavailable after three retries. Later loads honor the skip. Messages covered by a skipped ack or a discarded pending cumulative ack may be redelivered. Enable it only for disaster recovery.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerInactiveLedgerRolloverTimeSeconds
Time to rollover ledger for inactive topic (duration without any publish on that topic). Disable rollover with value 0 (Default value 0)

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerInactiveOffloadedLedgerEvictionTimeSeconds
Time to evict inactive offloaded ledger for inactive topic. Disable eviction with value 0 (Default value 600)

**Type**: `int`

**Default**: `600`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerInfoCompressionThresholdInBytes
ManagedLedgerInfo compression size threshold (bytes), only compress metadata when origin size more then this value.
0 means compression will always apply.


**Type**: `long`

**Default**: `16384`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerInfoCompressionType
ManagedLedgerInfo compression type, option values (NONE, LZ4, ZLIB, ZSTD, SNAPPY). 
If value is invalid or NONE, then save the ManagedLedgerInfo bytes data directly.

**Type**: `java.lang.String`

**Default**: `LZ4`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxAckQuorum
Max number of guaranteed copies (acks to wait before write is complete)

**Type**: `int`

**Default**: `5`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxBacklogBetweenCursorsForCaching
Maximum backlog entry difference to prevent caching entries that can't be reused
This has no effect when cacheEvictionByExpectedReadCount is enabled.

**Type**: `int`

**Default**: `1000`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxBatchDeletedIndexToPersist
Maximum number of partially acknowledged batch messages per subscription that will have their batch deleted indexes persisted. Batch deleted index state is handled when acknowledgmentAtBatchIndexLevelEnabled=true.

When this limit is exceeded, remaining batch message containing the batch deleted indexes will only be tracked in memory. In case of broker restarts or load balancing events, the batch deleted indexes will be cleared while redelivering the messages to consumers.

**Type**: `int`

**Default**: `200000`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxEnsembleSize
Max number of bookies to use when creating a ledger

**Type**: `int`

**Default**: `5`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxEntriesPerLedger
Max number of entries to append to a ledger before triggering a rollover.

A ledger rollover is triggered after the min rollover time has passed and one of the following conditions is true: the max rollover time has been reached, the max entries have been written to the ledger, or the max ledger size has been written to the ledger

**Type**: `int`

**Default**: `50000`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxLedgerRolloverTimeMinutes
Maximum time before forcing a ledger rollover for a topic

**Type**: `int`

**Default**: `240`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxReadsInFlightPermitsAcquireQueueSize
Maximum number of reads that can be queued for acquiring permits for max reads in flight when managedLedgerMaxReadsInFlightSizeInMB is set (\>0) and the limit is reached.

**Type**: `int`

**Default**: `50000`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxReadsInFlightPermitsAcquireTimeoutMillis
Maximum time to wait for acquiring permits for max reads in flight when managedLedgerMaxReadsInFlightSizeInMB is set (\>0) and the limit is reached.

**Type**: `long`

**Default**: `60000`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxReadsInFlightSizeInMB
Maximum buffer size in MB for bytes read from storage (or from the cache). This is the memory retained by data read from storage (or cache) until it has been delivered to the Consumer Netty channel. This provides backpressure for BookKeeper and tiered storage reads, preventing the broker from having too many concurrent reads and running into Out of Memory errors when there are multiple concurrent reads to multiple concurrent consumers.
When left unset (empty), it defaults to the greater of dispatcherMaxReadSizeBytes and 15% of available JVM direct memory; dispatcherMaxReadSizeBytes is the minimum value so the limiter can never block the completion of a single read.
Set to 0 to disable the feature.
Set to a value greater than 0 to use that many MB.

**Type**: `java.lang.Long`

**Default**: `null`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxSizePerLedgerMbytes
Maximum ledger size before triggering a rollover for a topic (MB)

**Type**: `int`

**Default**: `2048`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxUnackedRangesToPersist
Max number of `acknowledgment holes` that are going to be persistently stored.

When acknowledging out of order, a consumer will leave holes that are supposed to be quickly filled by acking all the messages. The information of which messages are acknowledged is persisted by compressing in `ranges` of messages that were acknowledged. After the max number of ranges is reached, the information will only be tracked in memory and messages will be redelivered in case of crashes.
Note: when managedLedgerPersistIndividualAckAsLongArray is enabled (the default), the persisted size is bounded by the backlog size (the range of entries the cursor spans), not by this max number of unacked ranges. For BookKeeper ledger storage, with the default broker maxMessageSize and BookKeeper nettyMaxFrameSizeBytes, the state fits a backlog of about 30M entries (excluding the managedLedgerMaxBatchDeletedIndexToPersist storage, whose size is instead relative to the number of acknowledgment holes).

**Type**: `int`

**Default**: `200000`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxUnackedRangesToPersistInMetadataStore
Max number of `acknowledgment holes` that can be stored in MetadataStore.

If number of unack message range is higher than this limit then broker will persist unacked ranges into bookkeeper to avoid additional data overhead into MetadataStore.

**Type**: `int`

**Default**: `200000`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMaxWriteQuorum
Max number of copies to store for each message

**Type**: `int`

**Default**: `5`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMetadataOperationsTimeoutSeconds
operation timeout while updating managed-ledger metadata.

**Type**: `long`

**Default**: `60`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMinLedgerRolloverTimeMinutes
Minimum time between ledger rollover for a topic

**Type**: `int`

**Default**: `10`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerMinimumBacklogCursorsForCaching
Minimum cursors that must be in backlog state to cache and reuse the read entries.(Default =0 to disable backlog reach cache)
This has no effect when cacheEvictionByExpectedReadCount is enabled.

**Type**: `int`

**Default**: `0`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerMinimumBacklogEntriesForCaching
Minimum backlog entries for any cursor before start caching reads
This has no effect when cacheEvictionByExpectedReadCount is enabled.

**Type**: `int`

**Default**: `1000`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### managedLedgerNewEntriesCheckDelayInMillis
How long, in milliseconds, a cursor, such as that of a subscription, waits before it checks again when it finds no new messages to read. If there are still none then, it is notified when the next message is stored.
The delay lets messages that arrive close together be read and dispatched together. It can add about its own length to the end-to-end latency of consumers that keep up with the topic.
A smaller value can lower that latency, but can lead to more frequent reads and dispatches. This can cost more CPU in the broker and in the consuming applications, and may degrade consumption throughput. How much depends on the workload.
With 0, the cursor is notified of new messages without this delay. Default is 10.

**Type**: `int`

**Default**: `10`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerNumSchedulerThreads
Number of threads to be used for managed ledger scheduled tasks

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerPassword
Default  password to use when writing to BookKeeper. 

Default is ``.

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerPersistIndividualAckAsLongArray
When storing acknowledgement state, choose a more compact serialization format that stores individual acknowledgements as a bitmap which is serialized to an array of long values.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerPrometheusStatsLatencyRolloverSeconds
Managed ledger prometheus stats latency rollover seconds

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerReadAheadEnabled
Read ahead for cursors that read ranges of entries, such as subscriptions catching up with a backlog: when a cursor reads a range, the managed ledger also reads the next range of the same ledger into the entry cache, unless it's cached, so that the cursor's next read finds it in the cache or joins the read in progress instead of waiting for the storage. A cursor has at most one read ahead in progress; a read ahead takes no permits of managedLedgerMaxReadsInFlightSizeInMB that reads are waiting for, nor ones that would leave more than 70 % of the limit in use, and is skipped when the entry cache is at its eviction watermark (managedLedgerCacheEvictionWatermark). Set to false to disable it

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerReadEntriesCallbackInline
Allow successful ordinary multi-entry managed-ledger read callbacks to complete on the current thread. Fully cached reads may complete before the read method returns. Set false to restore ledger-executor affinity, including bounded inline completion when already on that executor. False also restores the Exclusive/Failover cache-hit handoff used before PR #26619. The JVM-wide property pulsar.managedLedger.maxReadCompletionDepth limits nested inline callbacks in both modes when callbacks issue another read before returning (default 10, values below 1 use 1); set it at JVM startup. The depth accepts Integer.decode syntax, including hexadecimal and leading-zero octal. At the limit, enabled mode queues to the JVM common ForkJoinPool; disabled mode queues to the ledger executor. If common-pool parallelism is at most 1, both use the ledger executor. Common-pool parallelism normally uses available processors minus one (at least one); override it with -Djava.util.concurrent.ForkJoinPool.common.parallelism. A limit of 1 queues every subsequent completion in a nested cached-read chain. This is not a dynamic setting: the completion policy is captured when a managed ledger opens and does not change for already loaded topics. Failure callbacks, single-entry reads, and replay callbacks are unaffected.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerReadEntryTimeoutSeconds
Read entries timeout when broker tries to read messages from bookkeeper (0 to disable it)

**Type**: `long`

**Default**: `0`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerStatsPeriodSeconds
How frequently to refresh the stats. (seconds). Default is 60 seconds

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerStorageClassName
The class of the managed ledger storage

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.ManagedLedgerClientFactory`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### managedLedgerTraceTaskExecution
Whether trace managed ledger task execution time

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### persistentUnackedRangesWithMultipleEntriesEnabled
If enabled, the maximum "acknowledgment holes" will not be limited and "acknowledgment holes" are stored in multiple entries.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### schemaLedgerForceRecovery
Skip schema ledger failure to forcefully recover topic successfully.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `true`

**Category**: Storage (Managed Ledger)

### brokerClientJcaProvider
PIP-478: the JCA (material) provider for the broker's own outbound (broker-to-broker) client connections — the outbound counterpart of jcaProvider, on the same axis. Unset uses the JVM provider search order.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: TLS

### brokerClientJsseProvider
PIP-478: the name of a JSSE (SSLContext) provider — a java.security.Provider that supplies an SSLContext (TLS) implementation (e.g. the BouncyCastle JSSE provider BCJSSE for FIPS, with BCFIPS registered separately as the crypto provider it uses) — used to build the broker's own outbound (broker-to-broker / replication) client TLS SSLContext. When set, the default factory builds the JDK engine with this provider as the SSLContext provider, overriding the engine choice. Resolved by preferring a provider already registered in the JVM (Security.getProvider), falling back to the ServiceLoader mechanism, and failing loudly when unresolvable.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: TLS

### brokerClientTlsFactoryClassName
PIP-478 TLS factory (PulsarTlsFactory) class name for the broker's own outbound (broker-to-broker) client connections (purpose BROKER_CLIENT). An empty value or the literal 'default' selects the built-in default factory composed from the brokerClient tls* settings, otherwise the named class is instantiated via its public no-arg constructor. This is the only outbound-client TLS path; the removed PIP-337 brokerClientSslFactoryPlugin keys are rejected at startup when set to a non-default value.

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `false`

**Category**: TLS

### brokerClientTlsFactoryConfig
PIP-478 configuration parameters for brokerClientTlsFactoryClassName. Accepts a JSON object or a comma-separated key=value list.

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `false`

**Category**: TLS

### jcaProvider
PIP-478: the name of a JCA (material) provider — a java.security.Provider supplying the KeyStore, CertificateFactory and KeyFactory engines that parse the TLS material (e.g. BCFIPS for FIPS, alongside jsseProvider=BCJSSE). A distinct axis from jsseProvider, which supplies the SSLContext: JSSE service types are never taken from this provider. Unset uses the JVM provider search order, i.e. the behaviour of releases before PIP-478. Applies to the broker's listeners.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: TLS

### jsseProvider
PIP-478: the name of a JSSE (SSLContext) provider — a java.security.Provider that supplies an SSLContext (TLS) implementation (e.g. the BouncyCastle JSSE provider BCJSSE for FIPS, with BCFIPS registered separately as the crypto provider it uses) — used to build the broker's server-side (listener/web) TLS SSLContext. A distinct axis from tlsProvider (the JDK-vs-OpenSSL engine switch): when set, the default factory builds the JDK engine with this provider as the SSLContext provider, overriding the engine choice. Resolved by preferring a provider already registered in the JVM (Security.getProvider), falling back to the ServiceLoader mechanism, and failing loudly when unresolvable.

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: TLS

### tlsAllowInsecureConnection
Accept untrusted TLS certificate from client

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: TLS

### tlsCertRefreshCheckDurationSec
Tls cert refresh duration in seconds. Set 0 to disable the background rotation check, so the TLS material loaded at startup is kept until restart.

**Type**: `long`

**Default**: `300`

**Dynamic**: `false`

**Category**: TLS

### tlsCertificateFilePath
Path for the TLS certificate file

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: TLS

### tlsCiphers
Specify the tls cipher the broker will use to negotiate during TLS Handshake.

Example:- [TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256]

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: TLS

### tlsClientAuthMode
Whether the TLS listeners ask connecting clients for a certificate (TLS client authentication): NONE does not request one, OPTIONAL requests one and accepts a connection without it (a presented certificate must be trusted), REQUIRE requires a trusted certificate.

When unset, it is REQUIRE if the deprecated tlsRequireTrustedClientCertOnConnect is true, OPTIONAL if authentication is enabled with AuthenticationProviderTls among the authenticationProviders, and NONE otherwise. A custom authentication provider that reads the client certificate needs OPTIONAL or REQUIRE. Setting NONE while AuthenticationProviderTls is enabled is a configuration error.

Requesting a certificate sends every client the names of all CAs in tlsTrustCertsFilePath or tlsTrustStore, or of the JVM default trust store when neither is set. With a large trust store, the TLS 1.3 handshake then spans several TLS records, which some clients fail to handle, so the trust store should hold only the CAs that issue client certificates.

**Type**: `org.apache.pulsar.common.tls.TlsClientAuthMode`

**Default**: `null`

**Dynamic**: `false`

**Category**: TLS

### tlsEnabled
Enable TLS

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: TLS

### tlsFactoryClassName
PIP-478 TLS factory (PulsarTlsFactory) class name for the broker's server-side TLS (binary listener and web server; purposes BROKER/PROXY/WEB). An empty value or the literal 'default' selects the built-in DefaultBrokerTlsFactory composed from these tls* settings, otherwise the named class is instantiated via its public no-arg constructor. This is the only server TLS path; the removed PIP-337 sslFactoryPlugin keys are rejected at startup when set to a non-default value.

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `false`

**Category**: TLS

### tlsFactoryConfig
PIP-478 configuration parameters for tlsFactoryClassName, passed to the factory as its init params. Accepts a JSON object or a comma-separated key=value list.

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `false`

**Category**: TLS

### tlsHostnameVerificationEnabled
Whether the hostname is validated when the broker creates a TLS connection with other brokers (e.g. geo-replication and broker-to-broker lookup). Enabled by default since Pulsar 5.0 (PIP-478): a peer broker whose certificate does not match its hostname/SAN is rejected.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: TLS

### tlsKeyFilePath
Path for the TLS private key file

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: TLS

### tlsProtocols
Specify the tls protocols the broker will use to negotiate during TLS Handshake.

Example:- [TLSv1.3, TLSv1.2]

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: TLS

### tlsTrustCertsFilePath
Path for the trusted TLS certificate file

**Type**: `java.lang.String`

**Default**: ``

**Dynamic**: `false`

**Category**: TLS

### webServiceTlsCiphers
Specify the tls cipher the proxy's web service will use to negotiate during TLS Handshake.

Example:- [TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256]

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: TLS

### webServiceTlsProtocols
Specify the tls protocols the proxy's web service will use to negotiate during TLS Handshake.

Example:- [TLSv1.3, TLSv1.2]

**Type**: `java.util.Set`

**Default**: `[]`

**Dynamic**: `false`

**Category**: TLS

### maxActiveTransactionsPerCoordinator
The max active transactions per transaction coordinator, default value 0 indicates no limit.

**Type**: `long`

**Default**: `0`

**Dynamic**: `false`

**Category**: Transaction

### numTransactionReplayThreadPoolSize
Number of threads to use for pulsar transaction replay PendingAckStore or TransactionBuffer.Default is 5

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: Transaction

### transactionBufferClientMaxConcurrentRequests
The max concurrent requests for transaction buffer client.

**Type**: `int`

**Default**: `1000`

**Dynamic**: `false`

**Category**: Transaction

### transactionBufferClientOperationTimeoutInMills
The transaction buffer client's operation timeout in milliseconds.

**Type**: `long`

**Default**: `3000`

**Dynamic**: `false`

**Category**: Transaction

### transactionBufferProviderClassName
Class name for transaction buffer provider. The default DispatchingTransactionBufferProvider routes segment:// topics to the metadata-driven MetadataTransactionBuffer (PIP-473) and persistent:// / topic:// topics to the legacy TopicTransactionBuffer. Set this to org.apache.pulsar.broker.transaction.buffer.impl.TopicTransactionBufferProvider to force the legacy buffer for all topics.

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.transaction.buffer.impl.DispatchingTransactionBufferProvider`

**Dynamic**: `false`

**Category**: Transaction

### transactionBufferSegmentedSnapshotEnabled
Whether to enable segmented transaction buffer snapshot to handle a large number of aborted transactions.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Transaction

### transactionBufferSnapshotMaxTransactionCount
Transaction buffer take snapshot transaction countIf transaction buffer enables snapshot segment, transaction buffer updates snapshot metadataafter the number of transaction operations reaches this value.

**Type**: `int`

**Default**: `1000`

**Dynamic**: `false`

**Category**: Transaction

### transactionBufferSnapshotMinTimeInMillis
The interval time for transaction buffer to take snapshots.If transaction buffer enables snapshot segment, it is the interval time for transaction buffer to update snapshot metadata.

**Type**: `int`

**Default**: `5000`

**Dynamic**: `false`

**Category**: Transaction

### transactionBufferSnapshotSegmentSize
Transaction buffer stores the transaction ID of aborted transactions and takes snapshots.This configuration determines the size of the snapshot segment. The default value is 256 KB (262144 bytes).

**Type**: `int`

**Default**: `262144`

**Dynamic**: `false`

**Category**: Transaction

### transactionCoordinatorEnabled
Enable transaction coordinator in broker

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Transaction

### transactionCoordinatorScalableTopicsEnabled
Enable the metadata-driven transaction coordinator used by scalable topics. When true, transaction wire commands flagged as scalable (sent by v5 SDK clients) are served by the metadata-store-backed coordinator, while legacy (v4) clients continue to be served by TransactionMetadataStoreService — the two coexist on the same cluster. Requires transactionCoordinatorEnabled = true. Enabled by default together with the dispatching transaction buffer and pending-ack store providers.

**Type**: `boolean`

**Default**: `true`

**Dynamic**: `false`

**Category**: Transaction

### transactionCoordinatorScalableTopicsGcIntervalSeconds
Interval, in seconds, at which the scalable-topics transaction coordinator sweeps for finalized transactions whose retention has elapsed and garbage-collects their metadata. Only relevant when transactionCoordinatorScalableTopicsEnabled = true.

**Type**: `int`

**Default**: `300`

**Dynamic**: `false`

**Category**: Transaction

### transactionCoordinatorScalableTopicsGcRetentionSeconds
How long, in seconds, a finalized (committed/aborted) transaction's metadata is retained before the scalable-topics transaction coordinator's GC sweep is allowed to delete it. Gives participants time to observe the outcome via the durable per-segment visibility state. Only relevant when transactionCoordinatorScalableTopicsEnabled = true.

**Type**: `int`

**Default**: `900`

**Dynamic**: `false`

**Category**: Transaction

### transactionCoordinatorScalableTopicsParallelism
Degree of parallelism for the scalable-topics transaction coordinator: how many independent coordinator instances run across the cluster. Each is leader-elected independently in the metadata store and coordinates the transactions whose id maps to it. Fixed at cluster bring-up — changing it later would strand the coordinator id encoded in existing transaction ids (and, because an aborted transaction's records are retained as long as its messages are, the value can only be reduced once all transactions created under the previous value have been fully cleaned up). All brokers must agree on this value; a mismatch is rejected at startup. Only relevant when transactionCoordinatorScalableTopicsEnabled = true.

**Type**: `int`

**Default**: `16`

**Dynamic**: `false`

**Category**: Transaction

### transactionCoordinatorScalableTopicsTimeoutSweepIntervalSeconds
Interval, in seconds, at which the scalable-topics transaction coordinator sweeps for timed-out open transactions and aborts them. Only the broker that owns partition 0 of the transaction-coordinator-assign topic runs the sweep. Only relevant when transactionCoordinatorScalableTopicsEnabled = true.

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Transaction

### transactionMetadataStoreProviderClassName
Class name for transaction metadata store provider

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.transaction.coordinator.impl.MLTransactionMetadataStoreProvider`

**Dynamic**: `false`

**Category**: Transaction

### transactionPendingAckLogIndexMinLag
MLPendingAckStore maintain a ConcurrentSkipListMap pendingAckLogIndex`,it store the position in pendingAckStore as value and save a position used to determinewhether the previous data can be cleaned up as a key.transactionPendingAckLogIndexMinLag is used to configure the minimum lag between indexes

**Type**: `long`

**Default**: `500`

**Dynamic**: `false`

**Category**: Transaction

### transactionPendingAckStoreProviderClassName
Class name for transaction pending ack store provider. The default DispatchingTransactionPendingAckStoreProvider routes subscriptions on segment:// topics to the metadata-driven MetadataPendingAckStore (PIP-473) and others to the legacy MLPendingAckStore. Set this to org.apache.pulsar.broker.transaction.pendingack.impl.MLPendingAckStoreProvider to force the legacy store for all subscriptions.

**Type**: `java.lang.String`

**Default**: `org.apache.pulsar.broker.transaction.pendingack.impl.DispatchingTransactionPendingAckStoreProvider`

**Dynamic**: `false`

**Category**: Transaction

### isRunningStandalone
Flag indicates whether to run broker in standalone mode

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: WebSocket

### webSocketConnectionsPerBroker
Number of connections per Broker in Pulsar Client used in WebSocket proxy

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: WebSocket

### webSocketMaxTextFrameSize
The maximum size of a text message during parsing in WebSocket proxy.

**Type**: `int`

**Default**: `1048576`

**Dynamic**: `false`

**Category**: WebSocket

### webSocketNumIoThreads
Number of IO threads in Pulsar Client used in WebSocket proxy

**Type**: `int`

**Default**: `1`

**Dynamic**: `false`

**Category**: WebSocket

### webSocketNumServiceThreads
Number of threads used by Websocket service

**Type**: `int`

**Default**: `20`

**Dynamic**: `false`

**Category**: WebSocket

### webSocketPingDurationSeconds
Interval of time to sending the ping to keep alive in WebSocket proxy. This value greater than 0 means enabled

**Type**: `int`

**Default**: `-1`

**Dynamic**: `false`

**Category**: WebSocket

### webSocketPulsarClientMemoryLimitInMB
Memory limit in MBs for direct memory in Pulsar Client used in WebSocket proxy

**Type**: `int`

**Default**: `0`

**Dynamic**: `false`

**Category**: WebSocket

### webSocketServiceEnabled
Enable the WebSocket API service in broker

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: WebSocket

### webSocketSessionIdleTimeoutMillis
Time in milliseconds that idle WebSocket session times out

**Type**: `int`

**Default**: `300000`

**Dynamic**: `false`

**Category**: WebSocket

## Deprecated
### loadBalancerBrokerComfortLoadLevelPercentage
Usage threshold to determine a broker is having just right level of load (only used by SimpleLoadManagerImpl)

**Type**: `int`

**Default**: `65`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerBrokerUnderloadedThresholdPercentage
Usage threshold to determine a broker as under-loaded (only used by SimpleLoadManagerImpl)

**Type**: `int`

**Default**: `50`

**Dynamic**: `false`

**Category**: Load Balancer

### loadBalancerMemoryResourceWeight
Memory Resource Usage Weight. Deprecated: Memory is no longer used as a load balancing item.

**Type**: `double`

**Default**: `0.0`

**Dynamic**: `true`

**Category**: Load Balancer

### loadBalancerPlacementStrategy
load placement strategy[weightedRandomSelection/leastLoadedServer] (only used by SimpleLoadManagerImpl)

**Type**: `java.lang.String`

**Default**: `leastLoadedServer`

**Dynamic**: `false`

**Category**: Load Balancer

### brokerServicePurgeInactiveFrequencyInSeconds
Deprecated. This setting has no effect and is retained for compatibility. Use brokerDeleteInactiveTopicsFrequencySeconds instead.

**Type**: `int`

**Default**: `60`

**Dynamic**: `false`

**Category**: Policies

### topicPublisherThrottlingTickTimeMillis
Deprecated. Topic publish rate limiting no longer uses a periodic check. This setting has no effect and is retained for compatibility.

**Type**: `int`

**Default**: `10`

**Dynamic**: `true`

**Category**: Policies

### replicationTlsEnabled
Deprecated. This setting has no effect and is retained for compatibility. Use brokerClientTlsEnabled instead.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Replication

### brokerPublisherThrottlingTickTimeMillis
Deprecated. Broker publish rate limiting no longer uses a periodic check. This setting has no effect and is retained for compatibility.

**Type**: `int`

**Default**: `50`

**Dynamic**: `true`

**Category**: Server

### configurationStoreServers
Configuration store connection string (as a comma-separated list). Deprecated in favor of `configurationMetadataStoreUrl`

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

### enableNamespaceIsolationUpdateOnTime
Deprecated. This setting has no effect and is retained for compatibility.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### globalZookeeperServers
Global Zookeeper quorum connection string (as a comma-separated list). Deprecated in favor of using `configurationStoreServers`

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

### numCacheExecutorThreadPoolSize
Deprecated. This setting has no effect and is retained for compatibility.

**Type**: `int`

**Default**: `10`

**Dynamic**: `false`

**Category**: Server

### numWorkerThreadsForNonPersistentTopic
Number of worker threads to serve non-persistent topic.
@deprecated - use topicOrderedExecutorThreadNum instead.

**Type**: `int`

**Default**: `-1`

**Dynamic**: `false`

**Category**: Server

### strictTopicNameEnabled
Deprecated. This setting has no effect on topic name validation and is retained for compatibility.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### zooKeeperAllowReadOnlyOperations
Is zookeeper allow read-only operations.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: Server

### zooKeeperCacheExpirySeconds
ZooKeeper cache expiry time in seconds. @deprecated - Use metadataStoreCacheExpirySeconds instead.

**Type**: `int`

**Default**: `-1`

**Dynamic**: `false`

**Category**: Server

### zooKeeperOperationTimeoutSeconds
ZooKeeper operation timeout in seconds. @deprecated - Use metadataStoreOperationTimeoutSeconds instead.

**Type**: `int`

**Default**: `-1`

**Dynamic**: `false`

**Category**: Server

### zooKeeperSessionTimeoutMillis
ZooKeeper session timeout in milliseconds. @deprecated - Use metadataStoreSessionTimeoutMillis instead.

**Type**: `long`

**Default**: `-1`

**Dynamic**: `false`

**Category**: Server

### zookeeperServers
The Zookeeper quorum connection string (as a comma-separated list). Deprecated in favour of metadataStoreUrl

**Type**: `java.lang.String`

**Default**: `null`

**Dynamic**: `false`

**Category**: Server

### managedLedgerMaxUnackedRangesToPersistInZooKeeper
Max number of `acknowledgment holes` that can be stored in Zookeeper.

If number of unack message range is higher than this limit then broker will persist unacked ranges into bookkeeper to avoid additional data overhead into zookeeper.
@deprecated - use managedLedgerMaxUnackedRangesToPersistInMetadataStore.

**Type**: `int`

**Default**: `-1`

**Dynamic**: `false`

**Category**: Storage (Managed Ledger)

### tlsRequireTrustedClientCertOnConnect
Deprecated: use tlsClientAuthMode=REQUIRE instead. Whether a trusted client certificate is required; the connection is rejected if the client certificate is missing or not trusted. Setting it to true together with tlsClientAuthMode=NONE or OPTIONAL is a configuration error.

**Type**: `boolean`

**Default**: `false`

**Dynamic**: `false`

**Category**: TLS


