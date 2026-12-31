<div align="center">

# ConnectMQ

### Connect every device. Run zero brokers.

A private, secure **managed MQTT broker** in minutes — with live dashboards, rules and alerts, and human oversight for AI agents built in.<br>
Connect sensors, machines, vehicles and apps without running a single server.

[![Website](https://img.shields.io/badge/website-connectmq.com-84cc16)](https://connectmq.com/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=badge)
[![Start free](https://img.shields.io/badge/start%20free-no%20credit%20card-0b2545)](https://app.connectmq.com/signup?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=badge)
[![Code samples](https://img.shields.io/badge/code%20samples-12%20languages-2ea44f)](https://github.com/connectmq/mqtt-code-samples)
[![MQTT](https://img.shields.io/badge/MQTT-3.1.1%20%26%205-660066)](https://connectmq.com/connectivity/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=badge)

<a href="https://connectmq.com/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=screenshot">
  <img src="assets/connectmq-website.png" alt="ConnectMQ — managed MQTT broker: connect sensors, PLC gateways, vehicles and smart homes to dashboards, backends, mobile apps and data platforms" width="900">
</a>

**[Start free](https://app.connectmq.com/signup?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=hero)** · [Pricing](https://connectmq.com/pricing/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=hero) · [Code samples](https://github.com/connectmq/mqtt-code-samples) · [Free public broker](https://connectmq.com/public-mqtt-broker/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=hero) · [AI agents & MCP](#connect-ai-agents-to-your-devices) · [Public API](#public-rest-api) · [Run in your cloud (BYOC)](https://github.com/connectmq/connectmq-broker-docker) · [Migration skills](#mqtt-broker-migration-skills-for-ai-agents)

</div>

---

## Why ConnectMQ

| | |
| --- | --- |
| ☁️ **Fully managed & serverless** | No servers to install, patch or scale. Your broker is ready in under a minute. |
| 🔐 **Private by default** | Every customer gets an isolated broker. TLS and secure WebSockets, a username and password per device. |
| 🛡️ **Per-topic access control (ACL)** | Decide which client may publish or subscribe to which topic — per username or client ID, with `${clientid}` / `${username}` placeholders. |
| 📊 **Live dashboards** | See every device and connection: online status, last values, message rates and connection history. |
| 🏭 **ISA-95 topic organisation** | Organise topics the way your plant is organised — enterprise, site, area, line, equipment. |
| 🔔 **Rules & alerts** | Threshold and anomaly rules on JSON payload fields, evaluated on the broker 24/7, with suggestions from each field's 14-day usual range. Alerts go to e-mail, signed webhooks, **Slack**, **Microsoft Teams** and **Telegram**. |
| 🧊 **3D Digital Twin** | Bind machines to their MQTT topics and see your factory in 3D, live. |
| 🤖 **AI agents & Public API** | Connect ChatGPT, Claude, Gemini, Cursor and other agents to your devices through the [MCP server](https://docs.connectmq.com/agentic-ai/overview), or automate from your own code with the [REST API](https://docs.connectmq.com/api/). |
| 🛡️ **Human approvals & AI governance** | [Approval rules](https://docs.connectmq.com/agentic-ai/approvals) allow, hold for 1–3 people or deny each AI agent change by action, MQTT topic and payload value — enforced by the API and the broker. Two-person rule, operator groups, escalation and hash-chained evidence packs support the [EU AI Act and IEC 62443](https://docs.connectmq.com/agentic-ai/ai-governance). |
| 🔌 **Standard MQTT, no lock-in** | MQTT 3.1.1 and MQTT 5 over TCP, TLS and WebSockets. Use any MQTT client — no SDK required. |

## A look inside ConnectMQ

<table>
  <tr>
    <td width="50%" valign="top"><a href="https://connectmq.com/monitoring/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=gallery"><img src="assets/dashboard.png" alt="ConnectMQ dashboard with the grouped left menu: broker status, active topics, unacknowledged alerts and live topic cards with each field's 14-day usual range and suggested alert rules" width="100%"></a><br><b>Live dashboard</b> — a live card for every topic, with each field's 14-day usual range and a suggested alert rule</td>
    <td width="50%" valign="top"><a href="https://connectmq.com/digital-twin/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=gallery"><img src="assets/digital-twin.png" alt="ConnectMQ Digital Twin for a fleet workspace: 3D trucks and vans on a map, each bound to its MQTT telemetry topic" width="100%"></a><br><b>3D Digital Twin</b> — every topic becomes a component of a live 3D scene that follows your use case</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://connectmq.com/rules-alerts/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=gallery"><img src="assets/rules.png" alt="ConnectMQ Alert Rules page: threshold rules such as {speed} > 110 with cooldown, notification channels, assignee and message template" width="100%"></a><br><b>Rules</b> — thresholds on JSON payload fields, such as <code>{speed} &gt; 110</code>, evaluated on the broker</td>
    <td width="50%" valign="top"><a href="https://connectmq.com/rules-alerts/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=gallery"><img src="assets/alerts.png" alt="ConnectMQ Alerts page: open alerts grouped by device, repeats collapsed, each with the value that raised it and a one-tap Acknowledge" width="100%"></a><br><b>Alerts</b> — grouped by device, repeats collapsed, the triggering value at a glance and one-tap acknowledge</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://docs.connectmq.com/agentic-ai/approvals#approval-rules"><img src="assets/human-approvals.png" alt="ConnectMQ Human Approvals, Approval Rules tab: factory templates with risk classes and the Try the rules box" width="100%"></a><br><b>Human approvals</b> — approval rules for AI agent changes, with factory templates and risk classes</td>
    <td width="50%" valign="top"><a href="https://docs.connectmq.com/agentic-ai/ai-governance#evidence-packs"><img src="assets/evidence-packs.png" alt="ConnectMQ Human Approvals, Evidence tab: export JSON, CSV or PDF, verify a file, export history with chain status and retention" width="100%"></a><br><b>Evidence packs</b> — JSON, CSV and PDF exports with a SHA-256 hash chain</td>
  </tr>
</table>

## Watch: MQTT broker with live dashboard & digital twin in minutes

<p align="center"><a href="https://www.youtube.com/watch?v=lLoYWwdXbS0"><img src="assets/video-mqtt-broker-dashboard-digital-twin.png" alt="Video: MQTT broker with live dashboard and 3D digital twin in minutes with ConnectMQ" width="720"></a></p>

In under three minutes: create device credentials, add MQTT topics, stream live data to the dashboard, see your devices in the 3D digital twin and fire an alert. **[▶ Watch on YouTube](https://www.youtube.com/watch?v=lLoYWwdXbS0)**

## Get started in 3 steps

1. **[Create a free account](https://app.connectmq.com/signup?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=steps)** — the Free plan needs no credit card.
2. **Get your broker:** pick a use case and ConnectMQ creates it; copy the host, username and password (later: **AI & integrations → MQTT Connection**).
3. **Connect your device** with any MQTT client — pick your language in the [code samples](https://github.com/connectmq/mqtt-code-samples).

## Connect AI agents to your devices

Your devices can talk to AI agents, and AI agents can talk to your devices, through ConnectMQ. Agents read live sensor values, listen for alerts and send commands to machines over MQTT. They use the broker you already have, with an API key you control.

<p align="center"><a href="https://docs.connectmq.com/agentic-ai/architecture"><b>Agentic AI architecture →</b></a></p>

| | |
| --- | --- |
| 🤖 **MCP server** | `https://mcp.connectmq.com/mcp`: 65 tools to list devices and topics, publish and read messages, wait for and investigate alerts, read topic insights, check approval rules, and manage credentials, client certificates, ACL rules, alert rules, notification channels and webhooks. [Docs](https://docs.connectmq.com/agentic-ai/mcp-server) |
| 🔑 **API keys** | Create one in the [console](https://app.connectmq.com/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=agents): **AI & integrations → API keys** in the left menu. Read-only (the default) or read-and-write, with an optional expiry and a human approval policy; you can revoke a key at any time. [Docs](https://docs.connectmq.com/agentic-ai/api-keys) |
| 🛡️ **Human approval** | Approval rules **allow**, **approve** (1–3 different people) or **deny** each change by action, MQTT topic and payload value. Agents pass a `reason`; approvers see it next to the current and requested value. AI agent MQTT credentials are held to the same rules by the broker (`0x87`). Requests reach e-mail, Slack, Teams, Telegram or webhooks, with escalation. [Docs](https://docs.connectmq.com/agentic-ai/approvals) · [AI governance for IoT/OT](https://docs.connectmq.com/agentic-ai/ai-governance) |
| 📄 **llms.txt** | [docs.connectmq.com/llms.txt](https://docs.connectmq.com/llms.txt): the docs as an index for AI tools, plus `llms-full.txt` and every page as Markdown. [Docs](https://docs.connectmq.com/agentic-ai/llms-txt) |
| 🧭 **Setup guides per agent** | [ChatGPT](https://docs.connectmq.com/agentic-ai/agents/chatgpt) · [Claude](https://docs.connectmq.com/agentic-ai/agents/claude) · [Gemini](https://docs.connectmq.com/agentic-ai/agents/gemini) · [Claude Code](https://docs.connectmq.com/agentic-ai/agents/claude-code) · [Cursor](https://docs.connectmq.com/agentic-ai/agents/cursor) · [Codex](https://docs.connectmq.com/agentic-ai/agents/codex) · [Grok Build](https://docs.connectmq.com/agentic-ai/agents/grok-build) · [DeepSeek](https://docs.connectmq.com/agentic-ai/agents/deepseek) · [Perplexity Computer](https://docs.connectmq.com/agentic-ai/agents/perplexity-computer) · [Manus](https://docs.connectmq.com/agentic-ai/agents/manus) · [Any MCP client](https://docs.connectmq.com/agentic-ai/agents/mcp-server) · [all agents](https://docs.connectmq.com/agentic-ai/overview) |

Add it to Claude Code in one line:

```bash
claude mcp add --transport http connectmq https://mcp.connectmq.com/mcp \
  --header "Authorization: Bearer cmqk_your_key"
```

Or in any MCP client that takes a JSON config (Cursor, Claude Desktop, VS Code and others):

```json
{
  "mcpServers": {
    "connectmq": {
      "url": "https://mcp.connectmq.com/mcp",
      "headers": { "Authorization": "Bearer cmqk_your_key" }
    }
  }
}
```

For clients that only accept a URL, use `https://mcp.connectmq.com/mcp/cmqk_your_key` and keep that URL secret.

Then ask your agent, for example: *"Which devices are offline right now?"*, *"Watch for alerts on line 1 and tell me what caused them"* or *"Send `{"action":"stop"}` to press 8"*.

Commands go to real machines, so risky changes can wait for a person: the API answers `202 ApprovalRequired`, people decide in the console (**AI & integrations → Human Approvals**), and the agent repeats the call once approved. Approval rules, the two-person rule and operator groups work on every plan; hash-chained **evidence packs** (Basic and Scale) export every request and decision for audits.

## Public REST API

Do everything from your own scripts, backends and automation tools: the same API key works for the [ConnectMQ Public API](https://docs.connectmq.com/api/) at `https://api.connectmq.com/v1`.

```bash
export CONNECTMQ_API_KEY=cmqk_your_key

# Online devices
curl "https://api.connectmq.com/v1/clients?state=online" -H "Authorization: Bearer $CONNECTMQ_API_KEY"

# Publish a command over MQTT
curl https://api.connectmq.com/v1/messages/publish \
  -H "Authorization: Bearer $CONNECTMQ_API_KEY" -H "Content-Type: application/json" \
  -d '{"topic":"acme/line1/press-08/cmd","json":{"action":"stop"},"qos":1}'

# Listen to a topic filter for 10 seconds
curl https://api.connectmq.com/v1/messages/read \
  -H "Authorization: Bearer $CONNECTMQ_API_KEY" -H "Content-Type: application/json" \
  -d '{"filter":"acme/#","seconds":10}'
```

| Area | What you can do | Docs |
| --- | --- | --- |
| Account & usage | Workspace, plan and quota usage | [Account](https://docs.connectmq.com/api/account) |
| Brokers & credentials | List brokers, create, reveal and delete MQTT credentials | [Brokers](https://docs.connectmq.com/api/brokers) |
| Clients | Online and offline devices, connection history | [Clients](https://docs.connectmq.com/api/clients) |
| Topics | Topic tree with last values, add and delete topics, digital twin bindings | [Topics](https://docs.connectmq.com/api/topics) |
| Messages | Publish, read for a few seconds, or stream (Server-Sent Events) | [Messages](https://docs.connectmq.com/api/messages) |
| Access control | ACL settings and rules, check a publish or subscribe | [ACL](https://docs.connectmq.com/api/acl) |
| Alerts | Alert rules, alerts, long-poll for new alerts, mark read or archived | [Alerts](https://docs.connectmq.com/api/alerts) |
| Topic insights | Usual range per field, suggested alert rules, apply or dismiss | [Insights](https://docs.connectmq.com/api/insights) |
| Notification channels | Webhook, Slack and Microsoft Teams channels for alert notifications | [Channels](https://docs.connectmq.com/api/notification-channels) |
| Webhooks | Signed HTTP callbacks for workspace events | [Webhooks](https://docs.connectmq.com/api/webhooks) |
| Governance & approvals | Approval requests, approval rules and dry-run check, audit log, team, client certificates | [Governance](https://docs.connectmq.com/api/governance) |

Good to know:

- **Publishing is fast.** The API keeps one connection per credential open while you publish (client ID `<credential client ID>_api`), so after the first call a publish takes about 0.1 s. Reads use `<credential client ID>_api-r1`. These connections are hidden from the device list unless you pass `includeApi=true`.
- **Alert rules** take effect within about 30 seconds. Their conditions and messages use JSON payload fields such as `{temperature}`.
- **Webhooks** send `alert.raised`, `client.connected` and `client.disconnected` events to your HTTPS endpoint, signed with HMAC-SHA256 (`X-ConnectMQ-Signature`).
- **Held changes** return `202` with `code: "ApprovalRequired"`, the `approvalId`, `ruleName`, `risk` and `requiredApprovals`. Send `X-ConnectMQ-Reason` to tell approvers why; `POST /v1/approval-rules/check` tells you in advance whether a change would run, wait or be refused.

Interactive reference: [api.connectmq.com/docs](https://api.connectmq.com/docs) · OpenAPI 3: [api.connectmq.com/openapi/v1.json](https://api.connectmq.com/openapi/v1.json)

## Code samples

Ready-to-run examples in **[connectmq/mqtt-code-samples](https://github.com/connectmq/mqtt-code-samples)** — each one works on the free public broker right away and on your private ConnectMQ broker by changing only the host and credentials.

| Language / platform | Library | Code | Guide |
| --- | --- | --- | --- |
| Python | paho-mqtt 2.x | [GitHub](https://github.com/connectmq/mqtt-code-samples/tree/main/python) | [connectmq.com](https://connectmq.com/code-samples/python/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=python) |
| Node.js | MQTT.js 5 | [GitHub](https://github.com/connectmq/mqtt-code-samples/tree/main/nodejs) | [connectmq.com](https://connectmq.com/code-samples/nodejs/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=nodejs) |
| ESP32 | PubSubClient (Arduino) | [GitHub](https://github.com/connectmq/mqtt-code-samples/tree/main/esp32) | [connectmq.com](https://connectmq.com/code-samples/esp32/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=esp32) |
| Go | Eclipse Paho Go | [GitHub](https://github.com/connectmq/mqtt-code-samples/tree/main/go) | [connectmq.com](https://connectmq.com/code-samples/go/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=go) |
| CLI (mosquitto) | mosquitto_pub / mosquitto_sub | [GitHub](https://github.com/connectmq/mqtt-code-samples/tree/main/cli) | [connectmq.com](https://connectmq.com/code-samples/cli/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=cli) |
| Java | Eclipse Paho Java Client | [GitHub](https://github.com/connectmq/mqtt-code-samples/tree/main/java) | [connectmq.com](https://connectmq.com/code-samples/java/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=java) |
| C# (.NET) | MQTTnet 4 | [GitHub](https://github.com/connectmq/mqtt-code-samples/tree/main/csharp) | [connectmq.com](https://connectmq.com/code-samples/csharp/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=csharp) |
| Rust | rumqttc | [GitHub](https://github.com/connectmq/mqtt-code-samples/tree/main/rust) | [connectmq.com](https://connectmq.com/code-samples/rust/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=rust) |
| Dart (Flutter) | mqtt_client | [GitHub](https://github.com/connectmq/mqtt-code-samples/tree/main/dart-flutter) | [connectmq.com](https://connectmq.com/code-samples/dart-flutter/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=dart-flutter) |
| Swift / Kotlin | CocoaMQTT (iOS) · HiveMQ MQTT Client (Android) | [GitHub](https://github.com/connectmq/mqtt-code-samples/tree/main/swift-kotlin) | [connectmq.com](https://connectmq.com/code-samples/swift-kotlin/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=swift-kotlin) |
| Home Assistant | MQTT integration | [GitHub](https://github.com/connectmq/mqtt-code-samples/tree/main/home-assistant) | [connectmq.com](https://connectmq.com/code-samples/home-assistant/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=home-assistant) |
| Node-RED | mqtt in / mqtt out nodes | [GitHub](https://github.com/connectmq/mqtt-code-samples/tree/main/node-red) | [connectmq.com](https://connectmq.com/code-samples/node-red/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=node-red) |

## Try it now: the free public MQTT broker

No sign-up, no setup — point any MQTT client at `broker.connectmq.com`:

<p align="center"><a href="https://connectmq.com/public-mqtt-broker/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=public-shot"><img src="assets/public-broker.png" alt="Free public MQTT broker broker.connectmq.com — MQTT 3.1.1 and 5 over TCP, TLS, WebSocket and secure WebSocket" width="720"></a></p>

| Protocol | URL |
| --- | --- |
| MQTT (TCP) | `mqtt://broker.connectmq.com:1883` |
| MQTT over TLS | `mqtts://broker.connectmq.com:8883` |
| WebSocket | `ws://broker.connectmq.com:8083/mqtt` |
| Secure WebSocket | `wss://broker.connectmq.com:8084/mqtt` |

```bash
# Terminal 1: subscribe
mosquitto_sub -h broker.connectmq.com -p 1883 -t "your-project/sensors/#" -v

# Terminal 2: publish
mosquitto_pub -h broker.connectmq.com -p 1883 -t "your-project/sensors/temperature" -m '{"temperature":21.5}'
```

> ⚠️ The public broker is **shared**: anyone can subscribe to any topic. Use a unique topic prefix and never send confidential data. For real devices, use a [private ConnectMQ broker](https://app.connectmq.com/signup?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=public-warning). [About the public broker](https://connectmq.com/public-mqtt-broker/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=public-warning)

## Public vs. private broker

| | Free public broker | Private broker on ConnectMQ |
| --- | --- | --- |
| Account | Not needed | Free sign-up, no credit card |
| Who can read your topics | **Anyone** | Only your devices |
| Encryption | Optional (TLS on 8883) | TLS on every connection |
| Authentication | None | Username and password per device |
| Topic access control (ACL) | No | Yes, per topic and per client |
| Dashboards, rules & alerts | No | Yes |
| Use it for | Learning, demos, quick tests | Real devices and production |

## Plans

| Plan | Price | Session minutes | Concurrent connections | Max message size |
| --- | --- | --- | --- | --- |
| **Free** | $0 — no credit card | 10,000 in total (one-time) | 5 | 256 KB |
| **Basic** | $39/mo | 1,000,000 / month | 100 | 256 KB |
| **Scale** | $199/mo | 10,000,000 / month | 1,000 | 256 KB |

Every plan includes dashboards, broker-side alert rules (Free 5, Basic 50, Scale unlimited) and topic insights: the 14-day usual range of each numeric field with one-tap alert suggestions (Free: up to 10 fields). Human approval for AI agent actions is on every plan. Basic and Scale add per-topic ACL, 30-minute message history, ConnectMQ Edge, client certificates (mTLS), SSO, the audit log and evidence packs.

Basic and Scale are billed monthly: cancel anytime, 30-day money-back guarantee. Prices in USD, excluding VAT.

See all details on the [pricing page](https://connectmq.com/pricing/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=plans).

## Run the broker in your own cloud (BYOC)

Keep message traffic on infrastructure you control: run a ConnectMQ broker node as a container in **AWS, Azure, Google Cloud, Kubernetes or any Docker host**, while ConnectMQ manages authentication, ACLs, quotas and usage reporting. Multi-arch image (`linux/amd64`, `linux/arm64`), runs as a non-root user.

```bash
docker pull connectmqcom/broker:latest        # Docker Hub
docker pull ghcr.io/connectmq/broker:latest   # GitHub Container Registry
```

| | |
| --- | --- |
| 📖 **BYOC documentation** | [connectmq/connectmq-broker-docker](https://github.com/connectmq/connectmq-broker-docker): ports, environment variables, TLS, sizing, troubleshooting |
| ☁️ **Deployment guides** | [Docker Compose](https://github.com/connectmq/connectmq-broker-docker#1-docker--docker-compose-any-vm-or-on-premises-server) · [AWS (ECS Fargate + NLB, EC2)](https://github.com/connectmq/connectmq-broker-docker#2-aws) · [Azure (ACI, Container Apps, VM)](https://github.com/connectmq/connectmq-broker-docker#3-microsoft-azure) · [Google Cloud (GCE, GKE)](https://github.com/connectmq/connectmq-broker-docker#4-google-cloud) |
| 🐳 **Docker Hub** | [connectmqcom/broker](https://hub.docker.com/r/connectmqcom/broker) |
| 📦 **GitHub package** | [ghcr.io/connectmq/broker](https://github.com/connectmq/connectmq-broker-docker/pkgs/container/broker) |

## MQTT broker migration skills for AI agents

Moving to ConnectMQ from another broker or cloud IoT service? These skills give your AI coding agent (Claude Code, Claude.ai or any agent that reads `SKILL.md`) the playbook of an MQTT migration engineer: audit your current setup, convert ACLs and permissions, plan the migration, bridge both brokers, move clients in waves and roll back if needed.

| Migrating from | Skills repository |
| --- | --- |
| HiveMQ (CE, Enterprise, Cloud) | [connectmq/hivemq-migration-skills](https://github.com/connectmq/hivemq-migration-skills) |
| Eclipse Mosquitto | [connectmq/mosquitto-migration-skills](https://github.com/connectmq/mosquitto-migration-skills) |
| EMQX | [connectmq/emqx-migration-skills](https://github.com/connectmq/emqx-migration-skills) |
| VerneMQ | [connectmq/vernemq-migration-skills](https://github.com/connectmq/vernemq-migration-skills) |
| AWS IoT Core | [connectmq/aws-iot-core-migration-skills](https://github.com/connectmq/aws-iot-core-migration-skills) |
| Azure IoT Hub | [connectmq/azure-iot-hub-migration-skills](https://github.com/connectmq/azure-iot-hub-migration-skills) |

Install in Claude Code, for example: `/plugin marketplace add connectmq/hivemq-migration-skills`. Each repository's README covers manual and Claude.ai installation.

## Built for

[Industrial IoT](https://connectmq.com/industrial-iot/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=solutions) ·
[Smart Home](https://connectmq.com/smart-home/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=solutions) ·
[Fleet & Logistics](https://connectmq.com/fleet-logistics/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=solutions) ·
[Energy & Utilities](https://connectmq.com/energy-utilities/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=solutions) ·
[Connected Products](https://connectmq.com/connected-products/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=solutions) ·
[Prototyping & Education](https://connectmq.com/prototyping-education/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=solutions)

## Learn more

- 🤖 [Agentic AI & MCP server](https://docs.connectmq.com/agentic-ai/overview)
- 🛡️ [Human approval & AI governance](https://docs.connectmq.com/agentic-ai/ai-governance)
- 🧾 [Public API reference](https://docs.connectmq.com/api/)
- 🧭 [Tour of the console](https://docs.connectmq.com/getting-started/console-tour)
- 📘 [Developer quickstart](https://connectmq.com/developers/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=learn)
- 🔐 [Security](https://connectmq.com/security/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=learn)
- 🔌 [Connectivity](https://connectmq.com/connectivity/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=learn)
- 🧊 [Digital Twin](https://connectmq.com/digital-twin/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=learn)
- ✍️ [Blog](https://connectmq.com/blog/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=learn)


## MQTT tutorials

**58 step-by-step projects** with ready-to-run code: Python, JavaScript/TypeScript, React, Vue, Angular and Next.js, mobile and desktop apps (Android, iOS, Flutter, .NET MAUI, Qt, Unity), backend languages, ESP32 and other embedded devices, databases and time series (InfluxDB, TimescaleDB, MongoDB, SQLite), Grafana and Telegraf, plus CLI and testing tools. Each one runs on the free public broker and on your private ConnectMQ broker.

👉 **[Browse all MQTT tutorials](https://github.com/connectmq/mqtt-code-samples/tree/main/tutorials)** · [Read them on the ConnectMQ blog](https://connectmq.com/blog/category/iot-tutorials/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=tutorials)

---

<p align="center">
  <a href="https://connectmq.com/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=footer"><b>connectmq.com</b></a> ·
  <a href="https://app.connectmq.com/signup?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=footer">Start free</a> ·
  <a href="https://connectmq.com/why-connectmq/?utm_source=github&utm_medium=profile&utm_campaign=github-profile&utm_content=footer">Why ConnectMQ</a> ·
  <a href="https://github.com/connectmq/mqtt-code-samples">Code samples</a> ·
  <a href="https://docs.connectmq.com/agentic-ai/overview">AI agents</a> ·
  <a href="https://docs.connectmq.com/api/">Public API</a> ·
  <a href="https://github.com/connectmq/connectmq-broker-docker">BYOC / Docker</a>
</p>
