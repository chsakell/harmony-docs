---
description: Integrate GitHub activity to your Harmony projects
---

# GitHub

It is very easy to integrate **GitHub** activity to your Harmony instance. The integration is done through GitHub [webhooks](https://docs.github.com/en/webhooks/about-webhooks) requests which send a POST request with all the required information to the `GitHubController` controller existing in the <mark style="color:blue;">Harmony.Integrations.SourceControl</mark> application.

Integrating GitHub with your instance will allow you to see GIT activity such as branches, commits or pull requests, directly to your work items.

### Integration Configuration

There are two steps required to configure the GitHub integration. The first one is to configure the <mark style="color:blue;">Harmony.Integrations.SourceControl</mark> application & the next one is to setup the webhook URL on your GitHub account.&#x20;

#### Harmony.Integrations.SourceControl

This application is responsible to accept webhook requests coming from GitHub. It also exposes HTTP endpoints to the client via the gateway. Open its **appsettings.json** file and configure all the required connection strings for MongoDB, RabbitMQ & optionally ElasticSearch. For local development and assuming you have installed MonboDB & RabbitMQ as explained in the [installations.md](../configuration/dependencies/installations.md "mention") page, the configuration should look like the following, unless you used different options during installation:

```json
  "MongoDB": {
    "ConnectionURI": "mongodb://localhost:27017"
  },
  "BrokerConfiguration": {
    "Host": "localhost",
    "Port": 5672,
    "Username": "",
    "Password": "",
    "VirtualHost": ""
  },
  "GitHubConfiguration": {
    "WebhookSecret": "<the webhook's Secret on GitHub>",
    "WebhookLockTimeout": "00:00:05"
  },
  "ElasticConfiguration": {
    "Uri": "http://localhost:9200"
  }
```

#### Webhook secret

Harmony processes a webhook request only when GitHub has signed it with the webhook's **Secret**. GitHub sends the signature in the `X-Hub-Signature-256` header, and Harmony checks it against `GitHubConfiguration:WebhookSecret`. Without this check, anyone who can reach the URL could post fake pushes, branches or pull requests to your boards.

* Pick a long random value, for example the output of `openssl rand -hex 32`. Set the same value in Harmony and on GitHub (see [GitHub WebHooks](#github-webhooks) below).
* Keep it out of source control: set it as the environment variable `GitHubConfiguration__WebhookSecret` rather than in **appsettings.json**.
* **While no secret is configured, Harmony refuses every webhook request with 503.** Card Git activity stops updating until you set one.

Where to set it depends on how you run Harmony:

| How you run Harmony | Where the secret comes from |
| --- | --- |
| .NET Aspire (`Harmony.AppHost`) | Generated on the first run and kept in the AppHost's user secrets as `Parameters:github-webhook-secret`. Copy that value into GitHub, or replace it with your own. |
| Docker Compose | The `GITHUB_WEBHOOK_SECRET` variable, for example in your `.env` file. |
| Kubernetes (`.k8s`) | The `github-webhook-secret` key of the `harmony-secrets` Secret. It has no development default; add it to `base/secrets.env` or to your own Secret. |
| Visual Studio, `dotnet run` | The environment variable `GitHubConfiguration__WebhookSecret` of the SourceControl process. |

`WebhookLockTimeout` is optional. Harmony processes one request per repository at a time; a request that waits longer than this timeout for another one to finish gets 503. GitHub stops waiting for an answer after 10 seconds, so it must be between `00:00:00` and `00:00:10`; with any other value the SourceControl application does not start.

By default, <mark style="color:blue;">Harmony.Integrations.SourceControl</mark> application runs on port **7113** as you can find in the **Properties/launchSettings.json** file. When running locally, you need to create a public URL that forwards the GitHub requests to your local instance and for this you can use [ngrok](https://ngrok.com/). It can generate a publicly accessible URL that forwards the requests to your local source control application.&#x20;

1. Create a free account & download the **ngrok agent** from [here](https://ngrok.com/download).
2. Extract the agent in a folder of your preference, e.g. **C:/tools/ngrok**
3. As soon as you create an account, **ngrok** creates an **authtoken** for you which you can find in the [your-authtoken](https://dashboard.ngrok.com/get-started/your-authtoken) page.
4. Open a terminal and navigate to the folder where you extracted ngrok agent and run the following command to configure ngrok auth-token:

```
.\ngrok.exe config add-authtoken <your-auth-token-here>
```

5. The last step is to create the tunnel to your application running at port 7113. Run the following command:

```
.\ngrok.exe http https://localhost:7113
```

This will create a public URL that you are going to use it as a webhook to GitHub!

{% hint style="info" %}
Add the **Harmony.Integrations.SourceControl** application to your startup projects in case you run Harmony using Visual Studio.

The application should be up and running when GitHub sends Webhook requests or client asks for a card's Git activity.
{% endhint %}

<figure><img src="../.gitbook/assets/ngrok-tunnel.png" alt=""><figcaption><p>ngrok public URL</p></figcaption></figure>

#### GitHub WebHooks

Sign in to your GitHub account and configure the **Settings/Webhooks** either on a repository level or on an organization level.

{% hint style="info" %}
If you have an organization with many repositories then it's more convenient to configure the webhooks on organization level because you only required to do it in one place. Otherwise you need to configure the webhooks in all of your repositories that are related to your harmony instance.

Organizations are free to create by the way but aren't required to configure the integration with harmony
{% endhint %}

1. In the webhooks page of either your organization or in one of your repositories, fill the `Payload URL` with the ngrok URL generated in the previous step and set the _Content type_ to **application/json**. Notice the you have to add an extra **/github** at the end of the URL in order to send the requests to the correct GitHub controller existing in the app.

<figure><img src="../.gitbook/assets/image.png" alt=""><figcaption><p>GitHub webhook</p></figcaption></figure>

2. Fill the **Secret** with the same value as Harmony's webhook secret (see [Webhook secret](#webhook-secret)). Requests without it are refused.
3. **Which events would you like to trigger this webhook?**\
   Select the **Let me select individual events** option and check the following events:

* Branch or tag creation
* Branch or tag deletion
* Pull requests
* Pushes

4. Activate the Webhook and save it. GitHub sends a **ping** request; in the webhook's **Recent Deliveries** tab it should show a green tick (200).

#### When a delivery fails

The webhook's **Recent Deliveries** tab shows the status Harmony answered for each request:

| Status | Meaning | What to do |
| --- | --- | --- |
| 200 | Processed, or an event Harmony does not use. | - |
| 401 | The signature is missing or does not match. | Set the same Secret on GitHub and in Harmony. |
| 500 | Harmony failed to process it, for example because MongoDB was down. | Check the SourceControl logs, then **Redeliver**. |
| 503 | No webhook secret is configured, or another request for the same repository took too long. | Configure the secret, or **Redeliver**. |

GitHub does not retry failed deliveries on its own. You can redeliver one from **Recent Deliveries** for 3 days ([GitHub docs](https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries)).

### Card Git Activity

When you open a board's card, you will find git activity information on the right sidebar. If there isn't any branch created for this item, then a suggested git command will help you to create one.&#x20;

{% hint style="warning" %}
Branch names should contain the serial key of each item so that harmony can match all the git activity. The serial key consists of the board's KEY configured when you created and the item's number. You can find this information either directly from the board or by opening any card.\
\
**Valid branch names examples:**\
Assuming you have a card item with serial key equal to **HARM-10** and title **Support GitHub integration**, here are a few suggested branch names that will work as expected.

* [x] harm-10-support-github-integration
* [x] feature/harm-10-support-github-integration
* [x] support-github-integration-harm-10
* [x] harm-10
* [x] feature/harm-10.support-github-integration

You don't have to use the card's title in your branch's name, the critical part that creates the bonding is the serial key, which in the previous case is the **harm-10**.\


* Harmony controller will try to figure out the serial key by running the **`([a-zA-Z]{3,5})-(\d+)`** regex on your branch name.&#x20;
* The serial key must stand on its own: the start or end of the name, or one of `/`, `-`, `_`, `.`, `,` or a space, must come directly before and after it. For example `harm-10x` and `wip#harm-10` link no card.
* If the name contains more than one serial key, the first one that stands on its own is used.
* Avoid adding other numbers in your branch name
{% endhint %}

<figure><img src="../.gitbook/assets/git-create-branch-command.png" alt="" width="563"><figcaption><p>Suggested git command to create a branch</p></figcaption></figure>

After creating a branch and as soon as it's being pushed to GitHub, the activity will be saved and displayed on the card's page. New commits or pull requests related to that branch will also get synced upon Webhook request.

<figure><img src="../.gitbook/assets/Screenshot 2024-04-28 131946.png" alt="" width="375"><figcaption><p>Git summary details on card's view</p></figcaption></figure>

Clicking the VIEW DETAILS button will show you even more detailed information for the git activity related to this issue.

<figure><img src="../.gitbook/assets/git-activity.png" alt=""><figcaption><p>Git activity</p></figcaption></figure>

### Notes

<mark style="color:blue;">Harmony.Integrations.SourceControl</mark> is exposed to the client via the Gateway. \
In a local dockerized environment you should run **ngrok** to expose the gateway's endpoint rather than the actual <mark style="color:blue;">Harmony.Integrations.SourceControl</mark>. Assuming the gateway runs on port **7108**, then the ngrok command should change to:

```
.\ngrok.exe http https://localhost:7108
```

Next the Webhook URL on GitHub will have the generated ngrok URL plus the **/sourcecontrol/github** segment. Notice the extra **/sourcecontrol** part added here. This is required because now the application is exposed through the Gateway app.

Pending a YouTube video tutorial to show all these in action...
