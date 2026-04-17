This project automates the detection and mitigation of SSH brute-force attacks. Built with n8n, it bridges the gap between raw server logs and active defense, transforming messy authentication data into structured intelligence and automated response actions.
🛠️ Tech Stack

    Orchestration: n8n

    Intelligence: AbuseIPDB API

    Logging: Notion API

    Alerting: Discord Webhooks

    Logic: JavaScript (Regex for data normalization)

📊 Workflow Lifecycle

    Detection: Ingests raw server logs via Webhooks.

    Normalization: A Custom JS Node extracts IP addresses and timestamps using Regex.

    Intelligence: Performs reputation scoring via AbuseIPDB.

    Decision Logic: An IF Node triggers response only for high-confidence threats (Score > 80%).

    Evidence Logging: Automatically archives incident details in a Notion Database.

    Real-time Alerting: Sends high-priority notifications to Discord.

    Active Mitigation: Issues a manual block request (optimized for Vercel Hobby plan constraints).

    Lifecycle
