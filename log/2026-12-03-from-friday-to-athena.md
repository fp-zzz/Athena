# From Friday to Athena

*Written December 3, 2026. Covers November 7 to 23.*

## What I set out to do

I wanted a personal assistant that belongs to me: my hardware, my models, my data. She should read my email, keep track of my calendar and school deadlines, help with tedious writing, and be reachable from my laptop, phone and iPad.

I set a few rules before building anything:

- No cloud AI services.
- Proton VPN stays on, on every device, all the time. Any way of reaching her has to work with that.
- Nothing gets sent without my approval.
- Text inside an email or web page is information, never an instruction. Someone could hide commands for an AI in a message, and she shouldn't follow them.

On November 7 I wrote an eight-step plan for an assistant called Friday.

## What changed

Most of the plan's goals survived. A lot of the plumbing didn't.

| | The plan (November 7) | What was running (November 23) |
|---|---|---|
| **Reaching her** | Open one port at home, guarded by a certificate on each device | No open ports. Every connection starts from the server and goes out. |
| **Phone and iPad** | A web app, plus push notifications through ntfy | Signal, with a number of her own |
| **Laptop** | The router's built-in VPN for admin access | NetBird and an SSH tunnel |
| **After a power cut** | Log in remotely and type the disk password | The server comes back by itself in about two minutes |
| **Email** | Proton Mail Bridge | Proton Mail Bridge |
| **Calendar** | Radicale, a calendar server I'd host myself | Undecided |

### The open port had to go

The original design had one door to the internet, with a strict guard on it. But my home connection is behind CGNAT, which means my internet provider shares one public address among many customers. Nothing outside can start a connection to my house, so opening a port on my router wouldn't do anything.

That turned out to fit what I wanted anyway. If every connection goes outward, there's no door to guard.

### Signal replaced the app

An iPhone or iPad only allows one VPN at a time, and mine is always Proton VPN. That ruled out reaching her through a second VPN on my phone such as Tailscale or NetBird. Signal though doesn't need a VPN, a domain name or an open port, and it runs on both my phone and iPad. So Athena got her own number, and I text her like anyone else.

### NetBird replaced Tailscale

I tried Tailscale for the laptop first. It wouldn't connect on campus Wi-Fi with Proton VPN on. That's when I was looking for alternatives and discovered NetBird. It was able to successfully connect so it was a clear choice. My laptop is the only device allowed to use it to reach the server, and only for SSH.

## What broke along the way

- **Odysseus kept hanging.** Ollama's default context, the amount of text a model can consider at once, was 4,096 tokens. Tool descriptions and images didn't fit. Raising it to 32,768 fixed it.
- **Tool calls failed on `gpt-oss:20b`.** Odysseus was picking a compact tool format automatically. Setting it to "Regular tools" worked right away.
- **Two programs wanted the same port.** The private search engine and signal-cli both use 8080 by default, so I had to move signal-cli.

## Why Athena

The server's name is odysseus. In the *Odyssey*, Athena is the goddess who guides Odysseus home. On November 22, I decided to change the name from Friday to Athena.

## Where that left things

By November 23 I could text Athena on Signal and get the same assistant, with the same memory that I had in the browser. I was able to connect my Proton Mail via Proton Bridge. Two models were running fully on my own graphics card: `gpt-oss:20b` for reasoning, at about 92 tokens per second, and `gemma4:12b` for looking at images, at about 76.

The calendar was the big open question. Proton Calendar has no official way for other programs to add events, and I hadn't found an option I liked.

## What's next

The next post is about Signal: how a small script that passed my texts to a model grew into something that handles multiple chats, photos, voice memos and PDFs.
