![Two Macs, one homelab. An illustration of two desktop computers and a phone.](images/homelab.png)

I run my own services on two Mac minis. One handles everyday tasks like documents and backups. The other runs development jobs and game servers. I built a Node.js hub and a SwiftUI app so I can check both machines from my phone.

## When should my phone buzz?

My hub discovers services from Docker and macOS. A single missed check can be a hiccup. I wait for repeated failures, send one alert and keep the incident open until the service recovers. Restarting the hub in the middle shouldn't make it forget what happened.

## What can the assistant do?

It can read service status and propose an action. I see the exact request before I approve it. Approval works once, and old requests expire.

## How I handle paperwork

I use a local model to help me read Polish letters in Turkish. Dates and amounts come from the original document. If a deadline depends on when I received a letter, the app asks me for the delivery date before calculating it.

## What I back up

Each game server runs in its own container. I keep the world and settings separate from the software I can download again. The server manager takes a backup before an update or a restore.

---

*This is a visual overview. The source code, configuration and personal data stay private.*
