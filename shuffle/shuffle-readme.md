<!--
IMAGE CHECKLIST (add your own screenshots, GitHub does not show this comment)
../Images/shuffle.jpg                     (tool logo, already in your repo)
../Images/shuffle/install-compose.png
../Images/shuffle/create-admin.png
../Images/shuffle/first-workflow.png
../Images/shuffle/webhook-test.png
../Images/shuffle/virustotal-node.png
../Images/shuffle/wazuh-alert-in-shuffle.png
../Images/shuffle/thehive-alert-created.png

VIDEO LINK: when your video is published, replace VIDEO_ID below and uncomment the block.
-->

<div align="center">

<img src="../Images/shuffle.jpg" alt="Shuffle SOAR" width="200"/>

# 🔀 Shuffle SOAR on Ubuntu: Install and Automate Your SOC

**A beginner-friendly guide to Shuffle, the open-source security automation platform with a visual workflow builder.**
Install with Docker → create your first workflow → connect Wazuh → enrich alerts → send them to TheHive.

![Shuffle](https://img.shields.io/badge/Tool-Shuffle_SOAR-FF8C37)
![Docker](https://img.shields.io/badge/Runs_on-Docker_Compose-2496ED?logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/OS-Ubuntu_Server-E95420?logo=ubuntu&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner_to_Intermediate-2BB673)
![Use](https://img.shields.io/badge/Use-Education_%26_Home_Lab-green)

Part of the **SEC W TOM** security tool installation series.

</div>

## 📺 Video tutorial

<!--
[![Shuffle SOAR Installation Video - SEC W TOM](https://img.youtube.com/vi/VIDEO_ID/maxresdefault.jpg)](https://youtu.be/VIDEO_ID)

▶️ **[Watch on YouTube: Shuffle SOAR installation](https://youtu.be/VIDEO_ID)**
-->

Follow the video and this README side by side. Subscribe to [@TOmSec-OG](https://www.youtube.com/@TOmSec-OG) for the full series.

> ⚠️ **Legal and ethical notice.** Use only your own lab systems and test data. Automation can take real actions (blocking, disabling accounts), so test in a lab first.

> 🔙 [Back to all tools](../README.md) · Related: [Wazuh](../Wazuh/wazuh-readme.md) · [TheHive & Cortex](../thehive/th-readme.md) · [Suricata](../Suricata/Suricata-README.md)

---

## 📑 Table of Contents

1. [What is Shuffle?](#1-what-is-shuffle)
2. [Key terms](#2-key-terms)
3. [How Shuffle is built](#3-how-shuffle-is-built)
4. [Requirements](#4-requirements)
5. [Lab setup](#5-lab-setup)
6. [Install Docker](#6-install-docker)
7. [Install Shuffle](#7-install-shuffle)
8. [First login and checks](#8-first-login-and-checks)
9. [Lab 1: Your first workflow (webhook)](#9-lab-1-your-first-workflow-webhook)
10. [Lab 2: Enrich an IP with VirusTotal](#10-lab-2-enrich-an-ip-with-virustotal)
11. [Lab 3: Connect Wazuh to Shuffle](#11-lab-3-connect-wazuh-to-shuffle)
12. [Lab 4: Create a TheHive alert from Shuffle](#12-lab-4-create-a-thehive-alert-from-shuffle)
13. [Security and good habits](#13-security-and-good-habits)
14. [Files, ports, and everyday commands](#14-files-ports-and-everyday-commands)
15. [Updating and uninstalling](#15-updating-and-uninstalling)
16. [Troubleshooting](#16-troubleshooting)
17. [Command cheat sheet](#17-command-cheat-sheet)
18. [References](#18-references)

---

## 1. What is Shuffle?

**Shuffle** is an open-source **SOAR** platform. SOAR stands for **Security Orchestration, Automation and Response**.

Think of a **factory assembly line** for security work. A SOC analyst repeats the same steps for every alert: read the alert, check the IP in a reputation service, open a ticket, notify the team. Shuffle lets you build that sequence **once, visually**, and then runs it automatically for every alert.

### What you get

| Feature | Meaning |
|---|---|
| **Visual workflow builder** | Drag and drop nodes on a canvas. Little or no coding |
| **Apps** | Ready-made connectors for many tools (threat intel, ticketing, messaging, SIEM) |
| **Triggers** | Start a workflow from a webhook, a schedule, or a user action |
| **Open source** | Free to self-host. A cloud version also exists at [shuffler.io](https://shuffler.io) |

### Why SOC teams use it

Faster response, fewer repetitive tasks, consistent steps every time, and analysts spend time on real investigation instead of copy-paste.

**Example automation:** Wazuh detects something → Shuffle checks the indicator in VirusTotal → Shuffle opens an alert in TheHive → the analyst gets a case with enrichment already attached.

---

## 2. Key terms

| Term | Meaning |
|---|---|
| **Workflow** | A saved automation made of connected nodes |
| **Node** | One step on the canvas (an app action or a trigger) |
| **App** | A connector to a tool or service (VirusTotal, TheHive, email, etc.) |
| **Action** | One thing an app can do (for example "get an IP report") |
| **Trigger** | What starts a workflow: **Webhook**, **Schedule**, **User input**, or **Subflow** |
| **Execution** | One run of a workflow |
| **Execution argument** | The data that started the run (for example the alert JSON). Written as `$exec` |
| **Variable** | A value passed between nodes, written with a `$` prefix |

---

## 3. How Shuffle is built

```mermaid
flowchart LR
    U((Analyst)) --> FE[Frontend<br/>web UI :3001 / :3443]
    FE --> BE[Backend<br/>API and workflow engine]
    BE --> DB[(OpenSearch<br/>stores workflows and runs)]
    BE --> OR[Orborus<br/>starts workers]
    OR --> W[Worker and App containers<br/>run each action]
    W --> EXT[Your tools and services<br/>VirusTotal, TheHive, Wazuh]
```

Shuffle runs as a **Docker Compose stack**: a frontend, a backend, an OpenSearch database, and a service (Orborus) that launches short-lived containers to run each app action. Exact container names can change between versions, so check `docker compose ps`.

---

## 4. Requirements

### ✅ Mandatory

| Item | Why |
|---|---|
| 64-bit Linux (this guide uses Ubuntu Server) | Host for Docker |
| **Docker** and the Docker Compose plugin | Shuffle runs as containers |
| **git** | To download Shuffle |
| **At least 4 GB RAM** available (official minimum, more is better) | OpenSearch and the containers need memory |
| `sudo` access and internet | Installing and pulling images |
| Free ports **3001** (HTTP UI) and **3443** (HTTPS UI), plus the ports the stack uses | Access to the web interface |

### 👍 Recommended (lab suggestions)

| Item | Suggestion |
|---|---|
| OS | Ubuntu Server 22.04 or 24.04 LTS |
| CPU / RAM / Disk | 4 vCPU, 8 GB RAM, 50 GB disk (a comfortable size for running workflows) |
| Extra | A VM snapshot before you start, a static IP |

> The official install guide describes this single-server Docker setup as **not scalable**. It is perfect for learning and labs. Larger deployments follow the official production-readiness docs.

---

## 5. Lab setup

```
┌──────────────────────┐      ┌─────────────────────┐      ┌─────────────────────┐
│ VM 1: Shuffle        │ ◄──  │ VM 2: Wazuh server  │      │ VM 3: TheHive       │
│ Docker stack         │      │ (alerts)            │      │ (cases)             │
│ 192.168.56.40:3001   │ ───► │ 192.168.56.10       │      │ 192.168.56.30:9000  │
└──────────────────────┘      └─────────────────────┘      └─────────────────────┘
      Shuffle receives alerts from Wazuh and creates alerts in TheHive
```

Labs 1 and 2 need only **VM 1**. Labs 3 and 4 use the Wazuh and TheHive VMs from the earlier guides (optional). Replace the example IPs with yours.

---

## 6. Install Docker

Run these on the **Shuffle VM**. This is Docker's official apt repository method for Ubuntu.

```bash
# Remove old or conflicting packages (safe if none are installed)
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc | cut -f1)

# Add Docker's GPG key
sudo apt update
sudo apt install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the Docker repository
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

# Install Docker Engine and the Compose plugin
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Check that Docker works:

```bash
sudo systemctl status docker
sudo docker run hello-world
docker compose version
```

> If any of these steps differs on your Ubuntu version, follow Docker's own page: <https://docs.docker.com/engine/install/ubuntu/>.

---

## 7. Install Shuffle

### Step 1: Download Shuffle

```bash
git clone https://github.com/Shuffle/Shuffle
cd Shuffle
```

### Step 2: Prepare the database folder

The `shuffle-database` folder stores Shuffle's data and must be owned by the OpenSearch user (ID 1000). Swap should be off for OpenSearch.

```bash
mkdir -p shuffle-database
sudo chown -R 1000:1000 shuffle-database
sudo swapoff -a
```

> If `chown` fails, create the user first, then retry:
> ```bash
> sudo useradd opensearch
> sudo chown -R 1000:1000 shuffle-database
> ```

### Step 3: Set the recommended kernel parameter

OpenSearch needs a higher memory-map limit:

```bash
sudo sysctl -w vm.max_map_count=262144
```

Make it survive a reboot:

```bash
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-shuffle.conf
sudo sysctl --system
```

### Step 4: Start the stack

```bash
sudo docker compose up -d
```

The first start downloads several images and can take a few minutes.

<p align="center">
  <img src="../Images/shuffle/install-compose.png" alt="docker compose up for Shuffle" width="85%"/>
</p>

### Step 5: Check the containers

```bash
sudo docker compose ps
```

Wait until the frontend, backend, OpenSearch, and Orborus containers show as running. If one keeps restarting, see [Troubleshooting](#16-troubleshooting).

> 💡 To run `docker` without `sudo`, add your user to the docker group (`sudo usermod -aG docker $USER`), then log out and back in.

---

## 8. First login and checks

1. Open a browser and go to:

   ```
   http://<SHUFFLE_IP>:3001
   ```

   (HTTPS is on port **3443**, with a self-signed certificate warning.)

2. **Shuffle has no default username or password.** On first visit, **create your own admin account** and choose a strong password. Then sign in with it.

3. Open **`/apps`** (for example `http://<SHUFFLE_IP>:3001/apps`). A list of apps should appear. If it is empty, wait a minute and refresh; if it stays empty, you may need to configure proxy settings (see the production-readiness docs).

<p align="center">
  <img src="../Images/shuffle/create-admin.png" alt="Create Shuffle admin account" width="70%"/>
</p>

If the apps load, your Shuffle installation is working. 🎉

---

## 9. Lab 1: Your first workflow (webhook)

**Goal:** receive data through a webhook and see it inside Shuffle.

1. Go to **Workflows** (Automate) and click **Create Workflow**. Name it `lab-first-workflow` and choose to start from scratch.
2. From **Triggers**, drag a **Webhook** node onto the canvas and connect it to the first action node.
3. Click the webhook, rename it (for example `lab_webhook`), and copy its **URI**. It looks like:

   ```
   http://<SHUFFLE_IP>:3001/api/v1/hooks/webhook_<long-id>
   ```

4. Click **Start** on the webhook so it becomes active.
5. Click the action node. Use the **Shuffle Tools** app with the action **Repeat back to me**, and set its call to `$exec` (the data that started the workflow). **Save** the workflow.

<p align="center">
  <img src="../Images/shuffle/first-workflow.png" alt="First workflow" width="85%"/>
</p>

6. From any machine, send a test alert:

   ```bash
   curl -X POST "http://<SHUFFLE_IP>:3001/api/v1/hooks/webhook_<long-id>" \
     -H "Content-Type: application/json" \
     -d '{"alert":"LAB test alert","src_ip":"203.0.113.10","severity":"high"}'
   ```

7. Open the workflow's **runs / executions** view and click the latest run. You should see the node's output containing your JSON.

<p align="center">
  <img src="../Images/shuffle/webhook-test.png" alt="Webhook execution result" width="85%"/>
</p>

> `203.0.113.10` is a documentation-only IP address, safe for testing. Field paths such as `$exec.src_ip` can differ by version. Type `$` in a field to use the autocomplete, and open an execution to see the real structure of the data.

---

## 10. Lab 2: Enrich an IP with VirusTotal

**Goal:** automatically look up an indicator.

1. Create a free account at VirusTotal and copy your **API key** (free keys have rate limits).
2. In your workflow, add the **VirusTotal** app. Open **`/apps`** first if the app needs to be **activated**.
3. In the VirusTotal node, paste your API key into the authentication field.
4. Choose the action that looks up an **IP address** report (action names vary slightly by app version) and set the IP input to the value from your webhook, for example `$exec.src_ip`.
5. Connect it after the webhook, **save**, and send the same `curl` test again.
6. Open the execution and read the VirusTotal result (for example the analysis statistics).

<p align="center">
  <img src="../Images/shuffle/virustotal-node.png" alt="VirusTotal node" width="85%"/>
</p>

**What you learned:** Shuffle can take data from one source, call an external service, and pass the result to the next step, with no manual work.

---

## 11. Lab 3: Connect Wazuh to Shuffle

Wazuh has a built-in **`shuffle` integration** that forwards alerts to a Shuffle webhook. See the [Wazuh guide](../Wazuh/wazuh-readme.md) for installing Wazuh.

### Step 1: Prepare the webhook in Shuffle

Create a workflow with a **Webhook** trigger named `Wazuh_alerts`, copy the URI, and click **Start**. The URI looks like `http://<SHUFFLE_IP>:3001/api/v1/hooks/webhook_<long-id>`.

### Step 2: Add the integration on the Wazuh server

Edit the manager configuration:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Add this block **inside `<ossec_config>`** (use **spaces, not tabs**):

```xml
<integration>
  <name>shuffle</name>
  <hook_url>http://<SHUFFLE_IP>:3001/api/v1/hooks/webhook_<long-id></hook_url>
  <level>7</level>
  <alert_format>json</alert_format>
</integration>
```

| Setting | Meaning |
|---|---|
| `name` | `shuffle` selects the built-in integration |
| `hook_url` | The full webhook URI you copied from Shuffle |
| `level` | Send alerts at this level **or above**. Level 3 sends a lot, so a higher number (such as 7) is kinder to a lab |
| `alert_format` | `json` |

To forward only **one specific rule** instead of a level, use `<rule_id>` in place of `<level>`.

### Step 3: Restart the Wazuh manager

```bash
sudo systemctl restart wazuh-manager
```

### Step 4: Generate an alert and watch it arrive

Trigger something on a Wazuh agent (for example the failed SSH logins from the [Wazuh guide](../Wazuh/wazuh-readme.md), Lab 2). Then open the workflow executions in Shuffle. The alert JSON from Wazuh appears as `$exec`.

<p align="center">
  <img src="../Images/shuffle/wazuh-alert-in-shuffle.png" alt="Wazuh alert received in Shuffle" width="85%"/>
</p>

In the **Shuffle Tools** app, use a **Repeat back to me** action with `$exec` to confirm delivery, then explore the structure. Wazuh alert fields are nested, for example paths like `$exec.all_fields...` or `$exec.text...` depending on version. Inspect a real execution to find the right path.

---

## 12. Lab 4: Create a TheHive alert from Shuffle

This completes the SOC pipeline from this series.

```mermaid
flowchart LR
    W[Wazuh alert] --> H[Shuffle webhook]
    H --> V[VirusTotal<br/>enrich indicator]
    V --> T[TheHive<br/>create alert]
    T --> C[Cortex<br/>analyzers]
```

### Step 1: Prepare TheHive

Using the [TheHive & Cortex guide](../thehive/th-readme.md), create a **service account** for Shuffle with only the permissions it needs, and generate an **API key** for it. Use a **dedicated account**, not the admin.

### Step 2: Add the TheHive app in Shuffle

1. Activate the **TheHive** app in **`/apps`**.
2. In a new node, authenticate with the **TheHive URL** (`http://<THEHIVE_IP>:9000`, use the IP, not `localhost`) and the **API key**.
3. Choose the action to **create an alert** and fill its fields (title, description, severity, observables) using values from earlier nodes, for example the Wazuh rule description and the VirusTotal result.

<p align="center">
  <img src="../Images/shuffle/thehive-alert-created.png" alt="Alert created in TheHive" width="85%"/>
</p>

### Step 4: Run it end to end

Trigger a Wazuh alert → Shuffle receives it → VirusTotal enriches it → an alert appears in TheHive → import it as a case and run Cortex analyzers.

> **Common problem: `400 Bad Request` from TheHive.** The auto-complete for execution arguments can insert wrong JSON paths. In the TheHive node, switch to the **Advanced** body field and write the JSON yourself, then replace values with `$` variables one at a time.

---

## 13. Security and good habits

| Action | Why |
|---|---|
| 🔐 Use a **strong admin password** | There is no default account, so yours is the only protection |
| 🧱 **Do not expose ports 3001 / 3443 to the internet** | Shuffle can run actions against your other tools |
| 🔒 Restrict access to your lab network | `sudo ufw allow from 192.168.56.0/24 to any port 3001 proto tcp` |
| 🐳 Know that Shuffle starts containers through Docker | The stack uses the Docker socket (check `docker-compose.yml`). Treat the Shuffle host as sensitive |
| 🔑 Treat API keys as secrets | VirusTotal and TheHive keys live inside workflows. Never share screenshots or exports with real keys |
| 👤 Use least-privilege service accounts | Shuffle's TheHive account should not be an admin |
| 🧪 Test automations in a lab first | A workflow that disables accounts or blocks IPs can cause damage if wrong |
| 💾 Back up the `shuffle-database` folder | Your workflows live there |
| 📸 Snapshot the VM | Fast recovery |

---

## 14. Files, ports, and everyday commands

### Files and folders (inside the `Shuffle` folder)

| Path | What it is |
|---|---|
| `docker-compose.yml` | The stack definition (containers, ports, settings) |
| `.env` | Environment settings used by the compose file |
| `shuffle-database/` | OpenSearch data: your workflows and execution history |

Make configuration changes in `docker-compose.yml` and `.env`.

### Ports

| Port | Used for |
|---|---|
| **3001** | Web UI (HTTP) |
| **3443** | Web UI (HTTPS, self-signed) |
| Others | The stack uses internal ports for the backend and OpenSearch. See `docker-compose.yml` for the full list on your version |

### Everyday commands (run inside the `Shuffle` folder)

| Task | Command |
|---|---|
| Start | `sudo docker compose up -d` |
| Stop | `sudo docker compose stop` |
| Restart | `sudo docker compose restart` |
| Status | `sudo docker compose ps` |
| Live logs (all) | `sudo docker compose logs -f` |
| Logs of one service | `sudo docker compose logs -f <service-name>` (names are in `docker compose ps`) |
| Running containers | `sudo docker ps` |

---

## 15. Updating and uninstalling

### Updating

Follow the official update guide for your version: <https://shuffler.io/docs/configuration#updating_shuffle>. **Back up `shuffle-database` and snapshot the VM first.**

### Uninstalling (lab)

```bash
cd Shuffle
sudo docker compose down
```

Your data stays in `shuffle-database/`. Delete the whole `Shuffle` folder only if you are sure you no longer need your workflows.

---

## 16. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `chown` says the user does not exist | The OpenSearch user is missing | `sudo useradd opensearch`, then run `chown` again |
| OpenSearch container keeps restarting | Memory-map limit, swap on, or wrong folder ownership | `sudo sysctl -w vm.max_map_count=262144`, `sudo swapoff -a`, `sudo chown -R 1000:1000 shuffle-database`, then `sudo docker compose restart` |
| Containers fail with low memory | Not enough RAM | Give the VM 8 GB or more |
| Web page does not load on 3001 | Containers not ready, firewall, or wrong IP | `sudo docker compose ps`, wait a few minutes, `sudo ufw allow 3001/tcp` |
| `/apps` is empty | Apps still loading, or the host cannot reach the internet or needs a proxy | Wait and refresh, check internet from the VM, configure proxy settings |
| App activation error (for example VirusTotal or TheHive) | Docker API version too low in the config | Community reports fix it by setting `DOCKER_API_VERSION` to `1.44` in **both** `docker-compose.yml` and `.env`, then restart the stack. Check your version's docs first |
| Webhook does not trigger | Workflow not started, wrong URL, or firewall | Click **Start** on the webhook, copy the URI again, use the Shuffle IP (not `localhost`) from other machines, open port 3001 |
| Wazuh alerts never arrive | Wrong `hook_url`, tabs in `ossec.conf`, or level too high | Use spaces, verify the URL with a `curl` test, lower `<level>`, check `/var/ossec/logs/ossec.log` |
| TheHive node returns `400 Bad Request` | Bad JSON from auto-complete | Use the **Advanced** body and write the JSON manually |
| HTTP or app node fails | App container stuck | `sudo docker restart <app_container_name>` |
| Port already in use | Another service uses 3001, 3443, or the stack's ports | `sudo ss -tulpn`, stop the other service or change the port in `docker-compose.yml` |

Handy debugging:

```bash
sudo docker compose ps
sudo docker compose logs --tail=100
sudo ss -tulpn | grep -E "3001|3443"
```

---

## 17. Command cheat sheet

```bash
# --- Install Shuffle (after Docker is installed) ---
git clone https://github.com/Shuffle/Shuffle && cd Shuffle
mkdir -p shuffle-database
sudo chown -R 1000:1000 shuffle-database      # if it fails: sudo useradd opensearch
sudo swapoff -a
sudo sysctl -w vm.max_map_count=262144
sudo docker compose up -d

# --- Check ---
sudo docker compose ps
# open http://<SHUFFLE_IP>:3001 and create the admin account, then visit /apps

# --- Test a webhook ---
curl -X POST "http://<SHUFFLE_IP>:3001/api/v1/hooks/webhook_<id>" -H "Content-Type: application/json" -d '{"alert":"LAB test","src_ip":"203.0.113.10"}'

# --- Wazuh integration block (inside <ossec_config> in ossec.conf) ---
# <integration>
#   <name>shuffle</name>
#   <hook_url>http://<SHUFFLE_IP>:3001/api/v1/hooks/webhook_<id></hook_url>
#   <level>7</level>
#   <alert_format>json</alert_format>
# </integration>
sudo systemctl restart wazuh-manager
```

---

## 18. References

- Shuffle project and install guide: <https://github.com/Shuffle/Shuffle> (install guide under `.github/install-guide.md`)
- Shuffle documentation: <https://shuffler.io/docs/>
- Updating Shuffle: <https://shuffler.io/docs/configuration#updating_shuffle>
- Wazuh integration with Shuffle: <https://wazuh.com/blog/wazuh-integration-with-shuffle/>
- Docker Engine for Ubuntu: <https://docs.docker.com/engine/install/ubuntu/>

> Shuffle changes quickly. This guide follows the official Linux (Docker) install guide. If a step differs in your version, follow the official docs and the files in your cloned `Shuffle` folder.

---

<div align="center">

### ⭐ If this guide helped you, star the repo and subscribe to **SEC W TOM**.

📺 [Channel @TOmSec-OG](https://www.youtube.com/@TOmSec-OG) · 💻 [GitHub THeOLdMAn48](https://github.com/THeOLdMAn48/)

**Learn - Secure - Grow**

*Educational use only. Use responsibly and legally.*

</div>
