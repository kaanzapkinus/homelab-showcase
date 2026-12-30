![Two Macs, one homelab. Two desktop computers and a phone connected by an orange cable.](images/homelab.png)

I run my homelab on two Mac minis. One handles everyday tasks like documents and backups. The other runs development jobs and game servers. I built a **Node.js hub** and a **SwiftUI app** so I can check both machines from my phone.

These are four decisions I made while building it. The illustrations use fictional examples. I keep the source code, configuration and live data private.

## When should my phone buzz?

The hub discovers services from Docker and macOS. A slow response can look like an outage, so I wait for repeated failures before sending an alert.

I tested what happens if the monitor itself restarts during an outage. It remembers the open incident and sends a recovery message when the service comes back. It doesn’t wake me up for every failed check.

![In this example, the third failed check triggers an alert. Two more failures and a hub restart produce no duplicate. A successful check closes the incident.](images/service-checks.png)

## Who can restart a service?

The assistant can check service health and suggest a restart. I review the exact action and its target before anything changes. Each approval works once. If I leave a request sitting for too long, it expires.

![A sample restart request. Approval allows a single restart. An expired request has no effect.](images/review.png)

## Reading letters locally

I built a tool that helps me read Polish letters in Turkish. A local language model translates the text. My code extracts dates and amounts directly from the document, and I can check the original wording alongside the translation.

For example, “reply within seven days of receipt” depends on when the letter arrived. The app asks me for that date before setting a reminder.

![An invented Polish letter asks for a reply within seven days of receipt. The delivery date is missing, so the app asks for it.](images/paperwork.png)

## What if I restore the wrong save?

I run each game server in its own container. I can download the server software again, but I can’t download a world people have spent hours building. I back up the files that change, including the world, settings and mods.

The server manager saves the current state before an update or a restore. If I pick the wrong backup, I still have a way back.

![A game world with a tower is saved before an earlier version without the tower is restored.](images/restore.png)
