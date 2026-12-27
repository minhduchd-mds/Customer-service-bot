# Bot Hub · Project 2027 showcase

## Product intent

One control plane for customer service automation and human handoff. Primary operator journey: Create → Connect → Teach → Go Live → Operate from Inbox. Deployment is self-hosted; a lightweight hosted console may point to a separately configured runtime.

## Evidence map

| Surface | Repository evidence | Showcase treatment |
| --- | --- | --- |
| Console navigation | [public/index.html](public/index.html) · [public/app.js](public/app.js) | Home, Bots, Conversations, Customers, Automations, Analytics, Settings |
| Bot setup and modes | [public/app.js](public/app.js) · [Architecture](docs/ARCHITECTURE.md) | Explain the wizard; do not imply authenticated providers |
| Handoff / Inbox | [Conversation persistence](docs/CONVERSATION-PERSISTENCE.md) | Illustrate an anonymized, synthetic conversation and a human handoff |
| Channel and widget boundaries | [Channels](docs/CHANNELS.md) · [Security](docs/SECURITY.md) | Clearly distinguish available adapters from successfully connected services |
| Local or VPS runtime | [Server](src/server.js) · [Dockerfile](Dockerfile) · [VPS deploy](docs/VPS-DEPLOY.md) | Runtime setup rather than claim of public live deployment |
| Windows artifact | [Windows workflow](.github/workflows/windows-desktop.yml) | Link to actual Actions/release evidence only when a build has succeeded |
| Hosted console | [Vercel config](vercel.json) · [README](README.md#vercel-console-vs-runtime) | Preview is labeled unless a runtime is configured |

## Visual direction (proposed, not implemented in this repository)

OMUI Cloud Blue, editorial hierarchy, white or cool neutral surfaces, restrained translucent chrome, ink text, blue action accents, original line icons. A large screen capture should carry the main message rather than decorating the page with fake charts. Use consistent 8px spacing; 24–32px radius on media cards, 12–16px on buttons, 44px minimum touch targets where practical. Strong keyboard focus, readable contrast and reduced-motion fallback. Avoid depicting invented AI metrics, customer counts or channel-connection success.

## Visual evidence capture plan

1. Run the local development command in [README](README.md#local-development).
2. Use synthetic customer/bot names only. Capture Console Home, bot wizard, bot overview and Conversations using a stable local runtime. Do not include real chats, access tokens, public QR sessions or provider secrets.
3. Capture desktop and narrow layout; record source commit, viewport, runtime/preview label and date. Export actual screenshots (not conceptual mockups). No capture or provider login is claimed by this documentation update.
4. Showcase links: [project page](https://minhduchd-mds.github.io/bot-hub/) and [repository](https://github.com/minhduchd-mds/Customer-service-bot). Treat the project page as a showcase, not a deployment of live messaging.
