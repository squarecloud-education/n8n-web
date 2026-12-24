<p align="center">
  <a href="https://squarecloud.app/en/templates/n8n-web"><img alt="n8n on Square Cloud: Workflow automation, online 24/7" src="https://cdn.squarecloud.app/png/github/cover/n8n.png" width="100%"></a>
</p>

# Host n8n on Square Cloud

Run your own [n8n](https://n8n.io/), the workflow automation tool, online 24/7 at an HTTPS address of yours. Install it from the dashboard with one form, or upload the ready-made zip from this repository. No coding needed.

**[Install n8n](https://squarecloud.app/en/templates/n8n-web)** · [Download project.zip](https://github.com/squarecloud-education/n8n-web/releases/latest) · [Full guide](https://docs.squarecloud.app/en/tutorials/how-to-deploy-n8n)

<table>
<tr>
<td width="33%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/tile/flow-dark.png"><img alt="Nodes of a workflow joined by wires" src="https://cdn.squarecloud.app/png/github/tile/flow-light.png" width="100%"></picture><br><b>Your workflows</b><br>Connect apps, APIs and databases in a visual editor.</td>
<td width="33%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/tile/domains-dark.png"><img alt="An address bar with a padlock" src="https://cdn.squarecloud.app/png/github/tile/domains-light.png" width="100%"></picture><br><b>Your address</b><br>HTTPS and webhooks on your own subdomain.</td>
<td width="33%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/tile/uptime-dark.png"><img alt="Bars of a server that never stopped" src="https://cdn.squarecloud.app/png/github/tile/uptime-light.png" width="100%"></picture><br><b>Always on</b><br>Webhooks and schedules run day and night.</td>
</tr>
</table>

| What you need | |
| --- | --- |
| Memory | 3 GB of RAM |
| Plan | [Standard](https://squarecloud.app/en/pricing), which has 4 GB of RAM and 4 vCPU, or higher |
| n8n version | `2.49.9`, pinned in `package.json` |
| Extra services | None |

## Install from the dashboard

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/dashboard-dark.png"><img alt="Pick the template, fill in the form and open your application" src="https://cdn.squarecloud.app/png/github/band/dashboard-light.png" width="100%"></picture></p>

1. Sign up on the [Square Cloud signup page](https://squarecloud.app/en/signup) and choose a [plan](https://squarecloud.app/en/pricing).
2. Open the [n8n template](https://squarecloud.app/en/templates/n8n-web) and choose the name and the subdomain. The port, the public address and the webhook address are filled in for you.
3. Install it, wait about 2 minutes and [create the owner account](#create-the-owner-account).

## Upload the project yourself

### 1. Create your account and choose a plan

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/account-dark.png"><img alt="Your account, the plan and the payment" src="https://cdn.squarecloud.app/png/github/band/account-light.png" width="100%"></picture></p>

Sign up on the [Square Cloud signup page](https://squarecloud.app/en/signup) with your email. Hosting on Square Cloud requires an active plan, and the upload asks for one. n8n needs **3 GB of RAM**, so choose the **Standard plan** or higher. The [pricing page](https://squarecloud.app/en/pricing) compares every plan.

### 2. Download the project

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/download-dark.png"><img alt="From the repository to a ready-made zip" src="https://cdn.squarecloud.app/png/github/band/download-light.png" width="100%"></picture></p>

Download **`project.zip`** from the [latest release](https://github.com/squarecloud-education/n8n-web/releases/latest). You don't need to extract it.

### 3. Upload it to Square Cloud

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/upload-dark.png"><img alt="The zip goes up and the application is online" src="https://cdn.squarecloud.app/png/github/band/upload-light.png" width="100%"></picture></p>

1. Open the [new application page](https://squarecloud.app/en/dashboard/new) and drop the `project.zip` there.
2. Check that **Publish with a subdomain** is on. Keep the suggested subdomain or choose your own, for example `my-n8n`: your n8n will be at `https://my-n8n.squareweb.app`.
3. Under **Environment variables**, check that these three name the same subdomain. The dashboard fills them with yours, also when you change it, unless you edited them by hand.

   | Variable | Example |
   | --- | --- |
   | `N8N_HOST` | `my-n8n.squareweb.app` |
   | `N8N_WEBHOOK_URL` | `https://my-n8n.squareweb.app/` |
   | `N8N_EDITOR_BASE_URL` | `https://my-n8n.squareweb.app/` |

4. Click **Deploy** and wait about 2 minutes while n8n installs.

Deploying another way, like the [CLI](https://github.com/squarecloudofc/cli)? Replace `{random-hash}-n8n` with your subdomain in all three.

## Create the owner account

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/owner-dark.png"><img alt="Your address, your account and nobody else's" src="https://cdn.squarecloud.app/png/github/band/owner-light.png" width="100%"></picture></p>

Open `https://my-n8n.squareweb.app`, with your subdomain, and create the owner account.

> [!WARNING]
> The first person to open the page becomes the owner. Create your account right after the deploy, before you share the address with anyone.

## Update n8n

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/update-dark.png"><img alt="A snapshot, the new version and the application online again" src="https://cdn.squarecloud.app/png/github/band/update-light.png" width="100%"></picture></p>

The version is pinned, so a new major version never breaks your instance on a reinstall. Your workflows and credentials are in the application's files, so update the application you have instead of uploading a new one:

1. Take a [snapshot](https://docs.squarecloud.app/en/getting-started/manage-your-app#snapshots).
2. Read the [n8n release notes](https://docs.n8n.io/changelog/release-notes) of the versions in between.
3. In the application's **Files**, change the version of `n8n` in `package.json`.
4. In the **⋯** menu of **Files**, use [Reinstall dependencies](https://docs.squarecloud.app/en/getting-started/manage-your-app#add-or-update-a-dependency). The application restarts on the new version.

If n8n doesn't open or the webhooks show the wrong address, the [full guide](https://docs.squarecloud.app/en/tutorials/how-to-deploy-n8n#common-errors) lists the common errors.

## What's inside

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/inside-dark.png"><img alt="The project's files, its settings and its start command" src="https://cdn.squarecloud.app/png/github/band/inside-light.png" width="100%"></picture></p>

- `package.json`: installs n8n at the pinned version and starts it.
- `squarecloud.app`: the [Square Cloud configuration file](https://docs.squarecloud.app/en/getting-started/config-file), with the memory and the subdomain.

## Help and contributing

- Questions about hosting: [Square Cloud support](https://squarecloud.app/en/support) or the [Discord community](https://discord.gg/squarecloudofc).
- A problem in this project: open an issue or a pull request in this repository.
- A security problem: report it in private, as the [vulnerability disclosure policy](https://squarecloud.app/en/legal/disclosure) explains.

More projects ready to host: [Square Cloud Education](https://github.com/squarecloud-education).

## Credits

n8n is made by [n8n GmbH](https://github.com/n8n-io/n8n) and distributed under [its own license](https://github.com/n8n-io/n8n/blob/master/LICENSE.md). This project only packages it for Square Cloud and is maintained by [@JoaoOtavioS](https://github.com/JoaoOtavioS).

<p align="center">
  <a href="https://squarecloud.app/en/signup"><img alt="Square Cloud: all-in-one cloud hosting. Applications, databases, storage, network and AI in one place" src="https://cdn.squarecloud.app/png/github/cover/footer-en.png" width="100%"></a>
</p>
