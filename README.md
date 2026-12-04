# Athena

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/dark_mode.svg">
    <img alt="Athena logo" src="assets/light_mode.svg">
  </picture>
</p>

Athena is my personal AI assistant. She runs on a server I own, with AI models that run on that server's graphics card, so no cloud AI service is involved. I text her on Signal, and she can read my E2EE email and calendar securely and locally. 

This repo is where I write down how I'm building her and issues that I faced along the way.

## Where things stand

*Updated December 3, 2026*

| What she does | Status |
|---|---|
| Chat over Signal, or in a web page on my laptop | Working |
| Understand photos, voice memos and PDFs sent over Signal | Working |
| Read and search my Proton Mail | Working |
| Draft and send email, only after I approve it | Working |
| Read my Proton Calendar and Canvas due dates | Working |
| Send me a text every weekday morning | Working |
| Add events to Proton Calendar, only after I approve them | New |
| A fuller morning brief with email, calendar and news | Planned |
| Text me breaking news about every 30 minutes (if there is any) | Planned |
| Find internship postings worth applying to | Planned |

## Build log

Newest first.

- **December 4, 2026:** [Getting Athena into Proton Calendar](log/2026-12-04-getting-athena-into-proton-calendar.md). No official way in, so she uses a hidden web browser.
- **December 4, 2026:** [Getting a local model to behave](log/2026-12-04-getting-a-local-model-to-behave.md). Repeated tool calls, blank answers, and the small program that fixes them.
- **December 4, 2026:** [Letting Athena read my Proton Mail](log/2026-12-04-reading-my-proton-mail.md). How she reads encrypted email on my own server, and why she can't send anything without me.
- **December 4, 2026:** [Texting Athena on Signal](log/2026-12-04-texting-athena-on-signal.md). How a 145-line script grew into something that handles chats, photos, voice memos and PDFs.
- **December 3, 2026:** [From Friday to Athena](log/2026-12-03-from-friday-to-athena.md). The plan I started with, and what I ended up building.

## What she's built with

- **[Odysseus](https://github.com/odysseus-dev/odysseus):** the self-hosted AI app that holds her chats, memory and tools
- **[Ollama](https://ollama.com):** runs the AI models on an AMD RX 6800
- **[signal-cli](https://github.com/AsamK/signal-cli):** gives her a Signal account of her own
- **[Proton Mail Bridge](https://proton.me/mail/bridge):** lets her read my encrypted email on the server
- **[NetBird](https://netbird.io):** my private connection to the server from my laptop
