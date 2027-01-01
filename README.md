## Application configuration (APP_CONFIG)

Dominus Broker requires an existing Kubernetes Secret containing the application configuration.

The Secret must contain a key named `env.json` with a valid JSON configuration matching the structure expected by Dominus Broker.

The configuration must include:

- **gRPC configuration:** listening port and API token.
- **REST configuration:** listening port, API token and allowed origins.
- **Redis configuration:** hostname, port, username, password, database indexes and stream/consumer settings.
- **Logging configuration:** logging mode and URL.
- **TLS configuration:** certificate paths, when TLS is enabled.

### Required configuration format

The following example illustrates the expected JSON structure:

```json
{
  "grpc_config": {
    "port": 5000,
    "api_token": "YOUR_GRPC_API_TOKEN"
  },
  "rest_config": {
    "port": 8000,
    "api_token": "YOUR_HTTP_API_TOKEN",
    "allow_origins": "0.0.0.0/0"
  },
  "cert_config": {
    "key_file": "/etc/dominus/certs/cert.key",
    "ssl_ca_cert": "/etc/dominus/certs/ca_cert.pem",
    "ssl_cert": "/etc/dominus/certs/cert.pem"
  },
  "redis_config": {
    "port": 6379,
    "memory_db": 0,
    "checker_db": 1,
    "host": "REDIS_HOST",
    "password": "REDIS_PASSWORD",
    "tls": false,
    "username": "REDIS_USERNAME",
    "idem_potency_ex": 10,
    "stream_id": "consumer",
    "group_id": "consumer-group"
  },
  "log_config": {
    "log_mode": "cmd",
    "log_url": ""
  }
}
```

### Important configuration requirements

**Redis connectivity**

Redis is a mandatory runtime dependency. The `redis_config` section must contain valid connection details and credentials for the Redis instance used by Dominus Broker.

- When using the Redis instance deployed by this Helm chart, configure the hostname and credentials of the internal Redis Service.
- When using an external Redis instance, configure its hostname, port and credentials.
- The Redis configuration in `env.json` must match the Redis deployment selected through the chart values.

**HTTP API token**

The `rest_config.api_token` value must match the API token configured in the Helm chart under `probes.api_token`, because this value is sent in the `x-api-key` HTTP header by the Kubernetes startup, liveness and readiness probes.

This requirement applies specifically to the HTTP health checks. It does not establish a requirement for the gRPC API token to have the same value.

**TLS certificates**

TLS is optional. When enabled, the certificate paths configured in `cert_config` must match the mounted certificate files.

When TLS is disabled, the application configuration must follow the application's supported non-TLS configuration. Do not assume that certificate paths alone enable or disable TLS.

### Creating the Kubernetes Secret

Create the Secret before installing Dominus Broker:

```bash
kubectl create secret generic dominus-broker-secrets \
  --namespace YOUR_NAMESPACE \
  --from-file=env.json=./env.json
```

Configure the chart values:

```yaml
secrets:
  existingSecret: dominus-broker-secrets
  keys:
    appConfig: env.json
```

The Deployment consumes this Secret through the `APP_CONFIG` environment variable.

**Security:** Never commit Redis passwords, API tokens or other credentials to source control. Store the configuration in a Kubernetes Secret or an external secrets management solution.