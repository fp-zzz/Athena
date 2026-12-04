# Texting Athena on Signal

*Written December 4, 2026. Covers November 22 to December 3.*

## What I set out to do

I wanted to text Athena from my phone the way I text anyone else, with Proton VPN on and no ports open at home. [The last post](2026-12-03-from-friday-to-athena.md) covers why I picked Signal for that.

## How it works

Athena has her own Signal account, and it lives on my server. A program called [signal-cli](https://github.com/AsamK/signal-cli) keeps that account connected. Next to it runs a Python script I call the bridge:

1. I send Athena a message on Signal.
2. signal-cli receives it on the server and hands it to the bridge.
3. The bridge checks that my number is on the list of people allowed to talk to her.
4. It passes the message to Odysseus, the app that holds her memory and tools.
5. Her answer comes back the same way.

## Three versions

### Version 1: a model I could actually text

The first bridge was 145 lines, finished on the night of November 22. It sent my text straight to the AI model and sent the answer back. It remembered the last 10 exchanges and forgot everything if it restarted.

It worked, but it wasn't really Athena. It had no long-term memory, no tools and no link to the chats in my browser. Its instructions even told the model, "You cannot send email, change calendars or act outside this chat yet."

### Version 2: the actual Athena

A little over an hour later, the second version sent my messages through Odysseus instead. Now Signal and the browser were the same assistant, with the same memory and tools, and my Signal chats showed up in the browser too.

### Version 3: more than text

By December 3 the bridge had grown to 766 lines. Most of that went into two things: managing chats, and understanding more than text.

I can now run everything from my phone with short commands:

| Command | What it does |
|---|---|
| `/chats` | Lists my chats, the same ones I see in the browser |
| `/chat 2` or `/chat <name>` | Switches to a chat, or starts a new one with that name |
| `/new` | Starts a fresh chat |
| `/rename <name>` | Renames the current chat |
| `/folder <name>` | Moves the current chat into a folder |
| `/status` | Shows how the server is doing |
| `/brief` | Sends my morning text right now |
| `ping` | Answers "Online." |

I can also send her more than words:

- **Photos:** a second model that can see, `gemma4:12b`, describes the photo and copies out any text in it. Athena answers from that description.
- **Voice memos:** Whisper turns the recording into text on my own server. Her reply starts with what she heard, so I can spot a mistake right away.
- **PDFs:** the bridge pulls out the text, up to 15,000 characters. If the PDF is a scan, the vision model reads the first three pages.

## What broke or had to change

- **Signal doesn't understand Markdown.** AI models love writing `**bold**` and tables, and on Signal that shows up as a mess of symbols. The bridge now converts it to Signal's own bold, italic and monospace, and turns tables into bullet points.
- **Emoji threw off the formatting math.** Signal needs to know exactly where bold text starts and ends, and it counts many emoji as two characters. The bridge has to count the same way.
- **Every chat was called "API Chat".** That's the name Odysseus gives chats started by another program. The bridge now sets a real name.
- **Old chats could stop working.** If I deleted a chat in the browser, or changed the model it was using, Signal was still pointing at it. Now the bridge starts a fresh chat with the same name and sends my message again.
- **Only one big model fits on the graphics card.** The vision model unloads as soon as it finishes a photo, so the main model can load again. Whisper runs on the processor, so it never competes for that memory.
- **The voice memo library broke with a newer version of another one.** The tool that runs Whisper expected an option that had been removed, so my script reads the audio itself.

## Keeping it private

- Messages from numbers that aren't on the list get no answer.
- The log records who she replied to, never what was said.
- Each person has an hourly limit on replies.
- The bridge saves which chat I'm in, not the messages. Those stay in Odysseus, on my server.

## What's next

The next post is about Proton Mail: how Athena reads my encrypted email, and why she can't send anything unless I approve it.
