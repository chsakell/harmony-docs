# 🚢 Deployment

When you are ready to deploy Harmony to a different environment _(e.g. staging or production)_, you need to setup the deployments for the following dependencies & apps:

### Dependencies to be installed

* [x] SQL Server _(or PostgreSQL)_
* [x] MongoDB Server
* [x] RabbitMQ
* [x] Redis instance _(optionally, required only if you run multiple instances of Harmony.SignalR)_

The dependencies can be installed either on premise infrastructure or use cloud/managed providers. In either case, you will need to configure their connection strings in all corresponding settings files _(basically **appsettings.\<environment>.json**)_.\
There isn't better documentation for installing them than their official pages.

### Applications to deploy

* [x] Harmony.Api
* [x] Harmony.SignalR
* [x] Harmony.Automations
* [x] Harmony.ApiGateway
* [x] Harmony.Notifications
* [x] Harmony.Integrations.SourceControl
* [x] Harmony.Client

All the above applications have been built with .NET 10 so you can follow Microsoft's [documentation](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/?view=aspnetcore-10.0) for thorough details on hosting and deployment.&#x20;

{% hint style="info" %}
**Observability**: every service exports OpenTelemetry traces, metrics and logs when `OTEL_EXPORTER_OTLP_ENDPOINT` is set (and optionally `OTEL_SERVICE_NAME`). Point it to any OTLP-compatible backend, e.g. the standalone Aspire dashboard, Jaeger, Grafana or Azure Monitor. The docker compose and Kubernetes files in the repository are a good starting point: they include persistent volumes, health checks and secrets.
{% endhint %}

{% hint style="warning" %}
**Attention for **<mark style="color:orange;">**Harmony.Client**</mark>

The front end of Harmony is a **Standalone Blazor wasm** web app which means it doesn't have any dependency on .NET Core hosting. That's why you may have noticed that nginx is used to serve the app in the docker containers.&#x20;

You are free to use any host of your preference such as nginx or IIS to host <mark style="color:orange;">Harmony.Client</mark>, but always treat it as a **static website**.
{% endhint %}

### Configurations - things to consider

* **ApiGateway**: The first thing you need to configure is the **ocelot.json** _DownstreamHostAndPorts_ property to match your environment URLs. All you have to do is change _localhost_ & _port_ property to the ones that reflects your custom environment. Things are easier if you use docker, since the **ocelot.docker.json** file is used instead, which uses the services names rather than fixed URLs. In any case, if you use docker for your new environment, you may have to configure that file accordingly. \
  Of course before configuring these settings you must have already configured & deploy Harmony.Api, Harmony.Automations & Harmony.Signalr applications.
* **Services**: For all web apps existing in the _Services_ solution folder, configure all the properties in the _appsettings.\<environment>.json_ file. Each app may have different dependencies, e.g. RabbitMq, MongoDb or SQL Server. Fill the correct connection strings for all of them to match your environment.
* **Harmony.Client**: The only property you need to configure is the _gatewayUrl_ property existing in the _**www/appsettings.\<environment>.json**_ file. This is the hosting URL for the <mark style="color:blue;">Harmony.ApiGateway</mark> application which should be publicly accessible.&#x20;

{% hint style="success" %}
All these settings are already configured for **local** development & debugging either directly from code or using docker containers so feel free to fully understand them before proceeding to installing Harmony to a new environment.
{% endhint %}

### Accounts, signing key and sign-in

Outside Development, Harmony.Api needs a signing key, creates no demo account and protects sign-in. Set these on Harmony.Api only, as environment variables (`__` separates the levels) or in your secret store. Never put them in **appsettings.json** or in source control.

| Setting | What to set |
| ------- | ----------- |
| `IdentityConfiguration__SigningKey` | **Required.** The key that signs access tokens: at least 32 bytes, for example the output of `openssl rand -base64 48`. Without it, or with a shorter key, the Api stops at startup with an error that names the setting. Keep it secret: anyone who has it can sign in as anyone. Changing it signs every user out. |
| `InitialAdministrator__Email` and `InitialAdministrator__Password` | Optional, both or neither. At startup the Api creates this administrator if no account has that email. The password needs 12 to 128 characters and must not be the account's email or username. Without them, no account exists and nobody can sign in. |
| `IdentityConfiguration__TrustedProxies__0`, `__1`, ... | The networks of your gateway, ingress or load balancer, as CIDR networks or single addresses. The Api reads the caller's address from `X-Forwarded-For` only through these. The default is the machine itself (`127.0.0.0/8`, `::1/128`). If you leave out a proxy that sits in front of the Api, every caller shares its address and one sign-in limit. |

The other settings have working defaults. Change them only if you need to:

| Setting | Default | Allowed |
| ------- | ------- | ------- |
| `IdentityConfiguration__AccessTokenMinutes` | 15 | 5 to 60 |
| `IdentityConfiguration__SessionIdleDays` | 7: a device that is not used for 7 days signs in again | 1 to 90, not above `SessionAbsoluteDays` |
| `IdentityConfiguration__SessionAbsoluteDays` | 30: every device signs in again 30 days after sign-in | 1 to 365 |
| `IdentityConfiguration__MaxSessionsPerUser` | 10 signed-in devices per user; the least recently used is signed out first | 1 to 100 |
| `IdentityConfiguration__LockoutAttempts` | 5 failed sign-ins in a row lock the account | 3 to 20 |
| `IdentityConfiguration__LockoutMinutes` | 15 | 1 to 1440 |
| `IdentityConfiguration__SignInRequestsPerMinute` | 10 sign-in requests per minute from one address; more get 429 | 1 to 10000 |

A value outside its range stops the Api at startup with an error that names the setting.

{% hint style="info" %}
The counters of the sign-in limit are kept in each Api instance, so with several Api replicas the effective limit is that many times the setting.
{% endhint %}

#### Demo accounts are for Development only

When Harmony.Api runs as **Development** (Aspire, Visual Studio, `dotnet run`), it creates two demo accounts with the published password `Pa$$w0rd!`: `admin@harmony.com` (Administrator) and `john@harmony.com`. In any other environment it creates neither, refuses sign-ins with that password, and logs a warning for each demo account that still has it.

#### Upgrading from 3.0.0 or earlier

Release 3.0.0 and earlier shipped one signing key and one administrator password for every installation, so anyone could sign in to any of them as administrator. Upgrade as follows:

1. Generate a key of at least 32 bytes, for example `openssl rand -base64 48`, and set it: `HARMONY_JWT_SIGNING_KEY` in **.env** for [docker compose](docker/README.md), `jwt-signing-key` in `harmony-secrets` for [Kubernetes](docker/kubernetes.md), `IdentityConfiguration__SigningKey` for any other host. [Aspire](aspire.md) generates its own.
2. Set `InitialAdministrator` to an administrator's email and a new password. If that account still has the published password, the Api replaces it at startup.
3. Behind an ingress or load balancer, add its network to `IdentityConfiguration__TrustedProxies`.
4. Deploy. The Api updates the database at startup (SQL Server or PostgreSQL), then refuses tokens signed with the old key, so every user signs in once.
5. Remove `AppConfiguration:Secret` from any configuration of your own. It is ignored.

Other accounts that still have the published password, such as `john@harmony.com`, can no longer sign in outside Development, and cannot reset their password themselves yet: forgot-password sends no email, and an administrator cannot set another user's password. Use step 2 for the account you need, and remove the others.

**Rolling back** to the previous release: set `AppConfiguration:Secret` to a new value. The previous release's settings contain the published key; if you leave it, anyone can forge tokens again. Users sign in once more; no data is lost.

**Passwords** set from this release on need 12 to 128 characters and must not be the published password or the account's email or username. Existing passwords keep working.

#### Following next: Debugging and running Harmony locally

{% content-ref url="before-running.md" %}
[before-running.md](before-running.md)
{% endcontent-ref %}

{% content-ref url="aspire.md" %}
[aspire.md](aspire.md)
{% endcontent-ref %}

{% content-ref url="../guide/workspaces/" %}
[workspaces](../guide/workspaces/)
{% endcontent-ref %}
