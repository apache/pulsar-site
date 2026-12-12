---
id: functions-develop-security
title: Enable security on functions
sidebar_label: "Enable security on functions"
description: Learn to enable security on functions in Pulsar.
---

````mdx-code-block
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
````

If you want to enable security on functions, complete the following steps.

## Prerequisites

- If you want to enable security on functions, you need to [enable security settings](functions-worker.md) on function workers first.


## Step 1: Configure function workers

To use the secret APIs from the context, you need to set the following two parameters for function workers.
* `secretsProviderConfiguratorClassName`
* `secretsProviderConfiguratorConfig`

Pulsar Functions provided two types of `SecretsProviderConfigurator` implementation and both can be used as the value of `secretsProviderConfiguratorClassName` directly:
* `org.apache.pulsar.functions.secretsproviderconfigurator.DefaultSecretsProviderConfigurator`: This is a barebones version of a secrets provider which wires in `ClearTextSecretsProvider` to the function instances.
* `org.apache.pulsar.functions.secretsproviderconfigurator.KubernetesSecretsProviderConfigurator`: This is used by default for running in Kubernetes and it uses Kubernetes built-in secrets and binds them as environment variables (via `EnvironmentBasedSecretsProvider`) within the function container to ensure that the secrets are available to the function at runtime.

Function workers use the `org.apache.pulsar.functions.secretsproviderconfigurator.SecretsProviderConfigurator` interface to choose the `SecretsProvider` class name and its associated configurations at the time of starting the function instances.

Function instances use the `org.apache.pulsar.functions.secretsprovider.SecretsProvider` interface to fetch the secrets. The implementation that `SecretsProvider` uses is determined by `SecretsProviderConfigurator`.

You can also implement your own `SecretsProviderConfigurator` if you want to use different `SecretsProvider` for function instances.

:::note

The Java, Python and Go Runtimes have the following two providers:
- ClearTextSecretsProvider (default for `DefaultSecretsProviderConfigurator`)
- EnvironmentBasedSecretsProvider (default for `KubernetesSecretsProviderConfigurator`)

:::

## Step 2: Get the secret

Once `SecretsProviderConfigurator` is set, you can get the secret using the [`Context`](functions-concepts.md#context) object as follows.

````mdx-code-block
<Tabs groupId="lang-choice"
  defaultValue="Java"
  values={[{"label":"Java","value":"Java"},{"label":"Python","value":"Python"},{"label":"Go","value":"Go"}]}>
<TabItem value="Java">

```java
import org.apache.pulsar.functions.api.Context;
import org.apache.pulsar.functions.api.Function;
import org.slf4j.Logger;

public class GetSecretValueFunction implements Function<String, Void> {

    @Override
    public Void process(String input, Context context) throws Exception {
        Logger LOG = context.getLogger();
        String secretValue = context.getSecret(input);

        if (!secretValue.isEmpty()) {
            LOG.info("The secret {} has value {}", input, secretValue);
        } else {
            LOG.warn("No secret with key {}", input);
        }

        return null;
    }
}
```

</TabItem>
<TabItem value="Python">

```python
from pulsar import Function

class GetSecretValueFunction(Function):
    def process(self, input, context):
        logger = context.get_logger()
        secret_value = context.get_secret(input)
        if secret_provider is None:
            logger.warn('No secret with key {0} '.format(input))
        else:
            logger.info("The secret {0} has value {1}".format(input, secret_value))
```

</TabItem>
<TabItem value="Go">

```go
func secretLoggerFunc(ctx context.Context, input []byte) {
    fc, ok := pf.FromContext(ctx)
    if !ok {
        logutil.Fatal("Function context is not defined")
    }

    secretValue, err := fc.GetSecret(ctx, string(input))

    if errors.Is(err, pf.ErrSecretNotFound) {
        logutil.Warnf("No secret with key %s", input)
    } else if err != nil {
        logutil.Errorf("Failed to read secret %s: %v", input, err)
    } else {
        logutil.Infof("Read secret %s (%d bytes)", input, len(secretValue))
    }
}
```

</TabItem>
</Tabs>
````

### Go functions

:::note

Reading secrets from Go functions is available in Pulsar 5.1.0 and later.

:::

- `fc.GetSecret(ctx, name)` returns `(string, error)`. When the secret is not declared for the function, the error matches `pf.ErrSecretNotFound`, so check it with `errors.Is(err, pf.ErrSecretNotFound)`.
- The package-level `pf.GetSecret(ctx context.Context, secretName string) (string, error)` reads a secret the same way and also works before `pf.Start` is called, for example to initialize a database client at startup: `password, err := pf.GetSecret(context.Background(), "DB_PASSWORD")`. Inside a handler, use `fc.GetSecret` instead.
- The Go runtime accepts `ClearTextSecretsProvider` and `EnvironmentBasedSecretsProvider` as provider names, together with their `secretsprovider.`-prefixed and fully-qualified `org.apache.pulsar.functions.secretsprovider.` forms, and an empty provider name, which means clear text and is what function workers that predate this feature send. Any other non-empty provider name fails closed: reading a declared secret returns an error wrapping `pf.ErrUnsupportedSecretsProvider`, and the runtime never falls back to clear-text secrets.
- Upgrade the function workers first, then deploy Go functions built with an SDK version that supports secrets. A function worker that predates secrets support in Go does not pass a secrets provider name to the Go instance, so on Kubernetes the function reads the secret references as clear text: a reference that is a JSON object fails with an error wrapping `pf.ErrUnsupportedSecretsProvider`. A string reference, which is returned as the secret value, can only reach the function through a custom or older configurator; the built-in `KubernetesSecretsProviderConfigurator` rejects secret values that are not maps before they reach the function.
