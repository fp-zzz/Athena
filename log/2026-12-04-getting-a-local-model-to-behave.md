# Getting a local model to behave

*Written December 4, 2026. Covers November 24 to December 3.*

## What I set out to do

By late November, Athena had tools she could use, like the ones for reading my email. The model running on my graphics card, `gpt-oss:20b`, was smart enough to use them. It just wasn't reliable about it. It would do the right thing, then do it again, or say nothing at all.

I wanted to fix that without switching to a cloud AI.

## How it works

Normally Odysseus, the app Athena runs in, talks straight to Ollama, the program that runs the model. I put a small Python program between them and called it the relay:

1. Odysseus sends a message meant for the model.
2. The relay cleans it up and passes it to Ollama.
3. The model answers.
4. The relay checks the answer, fixes common mistakes and passes it back.

The relay also adds Athena's core instructions to the top of every chat: who I am, how to answer and how to use her tools. They live in one text file, and the relay reads it again for every message. I can change how she behaves without restarting anything.

## What the model kept getting wrong

- **Calling the same tool twice.** It would check something, get the result, and then ask for the exact same thing again. Odysseus blocks repeats, so I'd see failed calls and a blank answer. Now the relay drops the repeat and tells the model to answer from the result it already has.
- **Saying nothing.** Sometimes the reply was just empty. The relay handles that the same way.
- **Writing the whole answer two or three times.** It would finish an answer, then call the tool again at the very end, which started everything over. The relay cuts off that last call.
- **Getting tool names wrong.** Odysseus gives tools long names, and the model liked to shorten them. Odysseus didn't recognize the short name and ignored the call. The relay changes it back to the full name.

## Giving it less to read

Two problems came down to how much text the model was getting.

**Too many tools.** Odysseus offered the model 78 tools, and it had to read the description of every one, on every message. That's more than 15,000 tokens, and it was most of the wait. Now the relay only sends the tools I actually use. The web browser tools are added only when my message is about a website.

**Too little conversation.** Odysseus asks how much text the model can handle at once, and Ollama doesn't answer that question in the way Odysseus asks it. So Odysseus guessed low and cut every chat down to about 1,800 tokens, which threw away the tool results. The model was being asked about things it could no longer see. Now the relay answers the question with the real number.

## Other things I tried for speed

- **Keeping the start of each message the same.** Ollama can skip re-reading text that hasn't changed, but only from the top down. One small change near the top makes it read everything again. The relay logs when that happens, so I can find what's causing it.
- **Testing the graphics card settings.** I wrote a script that times the model with two different memory settings and keeps the faster one.

## Things to watch out for

- If I ask for the same thing again within about 10 minutes, she may answer from the first result instead of checking again.
- If I need a tool that isn't on the short list, she doesn't know it exists. I have a switch that sends all of them again.
- The log normally records the shape of each chat, like which tools were used and how long messages were, not what I said. When her instructions change, it also saves a short snippet of them. A debug mode records the start of each message, so I only turn it on to fix something.

## What's next

The next post is about Proton Calendar, which has no official way for other programs to add events. Athena does it with a hidden web browser.
