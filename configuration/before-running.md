# 🏃‍♂️ Before running

{% hint style="success" %}
**The easiest way to run Harmony locally is .NET Aspire.** Set <mark style="color:blue;">**Harmony.AppHost**</mark> as the only startup project, or run `aspire run`. It starts SQL Server (or PostgreSQL), MongoDB, RabbitMQ, Redis and all Harmony services, and configures them for you. None of the steps below are needed in that case.
{% endhint %}

{% content-ref url="aspire.md" %}
[aspire.md](aspire.md)
{% endcontent-ref %}

### Running the apps through Visual Studio without Aspire

If you'd rather run the services against dependencies that you installed yourself, add all the web application projects to the **startup projects** list. Right click the solution and select **Configure Startup Projects..**

<figure><img src="../.gitbook/assets/startup-projects.png" alt=""><figcaption></figcaption></figure>

Set the Action to Start for the following projects:

* [x] Harmony.ApiGateway
* [x] Harmony.Api
* [x] Harmony.SignalR
* [x] Harmony.Client
* [x] Harmony.Automations
* [x] Harmony.Notifications
* [x] Harmony.Integrations.SourceControl

Before starting Harmony this way, complete all the following required steps:

### Required steps before running Harmony (without Aspire)

* [x] For local development, you have installed all the required software and configured the connection strings as described in the [installations.md](dependencies/installations.md "mention") guide.
* [x] You have an SQL Server or a PostgreSQL instance and you have configured **HarmonyConnection** connection string in <mark style="color:blue;">Harmony.Api</mark> and **HarmonyJobsConnection** connection string in <mark style="color:blue;">Harmony.Notifications</mark> & <mark style="color:blue;">Harmony.Automations</mark> respectively. Migrations can be run either manually or let the projects create the databases on start. Read the [sql-server.md](dependencies/databases/sql-server.md "mention") or the [postgresql.md](dependencies/databases/postgresql.md "mention") guides for more details.
* [x] You have a **MongoDB Server** instance running and you have configured the MongoDB:ConnectionURI property in the **appsettings.json** for <mark style="color:blue;">Harmony.Automations</mark> & <mark style="color:blue;">Harmony.Integrations.SourceControl</mark> projects.
* [x] You have configured the **gRPC** communication between the microservices as described in the [gRPC](dependencies/grpc.md) section.
* [x] You have a RabbitMQ instance running and you have configured the **BrokerConfiguration** setting in all required projects in their **appsettings.json** file.
* [x] **Optional**: You have a Redis instance up and running and you have configured the **RedisConnectionString** property in the <mark style="color:blue;">Harmony.SignalR</mark> project's appsettings.json file.&#x20;
* [x] **Important!** You have set the **gatewayUrl** property in the <mark style="color:blue;">**Harmony.Client**</mark> project's **www** folder, in the appsettings.json file, equal to <mark style="color:blue;">Harmony.ApiGateway</mark> host URL
* [x] You have set the _AppEndpointConfiguration:FrontendUrl_ in Harmony.Api. This will be used for email templates in order to configure any links to the front.
* [x] **Optional**: You have set a signing key for <mark style="color:blue;">Harmony.Api</mark> in the environment variable `IdentityConfiguration__SigningKey` (at least 32 bytes, for example from `openssl rand -base64 48`). Run as Development without one, the Api makes a random key on every start and logs a warning, so everyone signs in again after each restart. Outside Development the key is required; see [Accounts, signing key and sign-in](deployment.md#accounts-signing-key-and-sign-in).

Run as **Development**, Harmony.Api creates two demo accounts: `admin@harmony.com` (Administrator) and `john@harmony.com`, both with the password `Pa$$w0rd!`. They exist only in Development.

{% content-ref url="docker/" %}
[docker](docker/)
{% endcontent-ref %}

{% content-ref url="../guide/workspaces/" %}
[workspaces](../guide/workspaces/)
{% endcontent-ref %}
