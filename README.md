# payment-config-repo

Centralized configuration repository for the **Payment Platform** microservices, served through
[Spring Cloud Config Server](https://spring.io/projects/spring-cloud-config).

## Why a separate repository?

Externalizing configuration keeps credentials and environment-specific values out of the application
artifacts. The same immutable Docker image is promoted across environments; only the configuration
served by the Config Server changes.

## Layout

```
.
|-- application.properties              # shared by every service, every environment
|-- application-dev.properties          # shared by every service, dev only
|-- application-qa.properties
|-- application-prod.properties
|-- bff-payment/
|   |-- bff-payment.properties          # service defaults (all environments)
|   |-- bff-payment-dev.properties
|   |-- bff-payment-qa.properties
|   `-- bff-payment-prod.properties
|-- ms-payment-core/
|-- ms-bank-facade/
`-- bff-webhook-payment/
```

Spring Cloud Config resolves properties with the following precedence (highest first):

1. `{service}-{profile}.properties`
2. `{service}.properties`
3. `application-{profile}.properties`
4. `application.properties`

## Consuming this repository

Each service declares in its `bootstrap.properties`:

```properties
spring.application.name=bff-payment
spring.cloud.config.uri=${CLOUD_CONFIG_HOST}
```

and the active profile is injected by Kubernetes through `SPRING_PROFILES_ACTIVE`.

## Secrets

No secret value is ever committed to this repository. Secrets are referenced as environment variable
placeholders (for example `${CUSTOMER_API_KEY}`) and are resolved at runtime from Kubernetes
Secrets mounted into the pod.

## Config Server setup (reference)

```yaml
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/<your-user>/payment-config-repo
          default-label: main
          search-paths: '{application}'
```
