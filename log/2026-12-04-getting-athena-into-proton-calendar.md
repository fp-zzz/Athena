# Getting Athena into Proton Calendar

*Written December 4, 2026. Covers November 23 to December 4.*

## What I set out to do

I wanted to ask Athena "what do I have tomorrow?" and get my real schedule, with my Canvas due dates included. I also wanted to say "put a study block on Friday at 3" and have it show up in Proton Calendar.

The issue with Proton Calendar is it has no official way for other programs to do any of that.

## What I ruled out

- **Radicale.** My first plan was to host my own calendar server. That would have meant a second calendar next to the one I already use.
- **Unofficial Proton Calendar tools.** I looked at two. One had dealbreakers (privacy issues) for me, and the other was too new and covered far more than I needed.

So I went with the one thing that can always use Proton Calendar: a web browser.

## How it works

My server runs a browser with no window, controlled by a script. It uses Proton's own website pressing the same buttons I would.

I sign in once on my laptop with 2FA on. The script then saves that sign-in, and I copy it to the server. My password is never stored.

The saved sign-in is still as sensitive as a password, because it opens my account until it expires. My original plan said Athena would never hold my main Proton login, so this is a compromise. The browser and the sign-in belong to a separate user on the server that can't log in or run admin commands, and the AI model never sees either one. It can only ask for specific things, like "add this event".

## Reading my calendar

### Version 1: share links

Proton can make a private link for each calendar. Athena's first calendar tool downloaded those links and combined them with my Canvas feed.

It worked, but anyone who got one of those links could read that whole calendar. The links could also fail or fall behind, so an event I had just added might not show up.

### Version 2: Proton's own export

Now the hidden browser uses Proton's Export button to save a fresh copy of every calendar about every 20 minutes. Athena reads those copies, so there are no share links. If the copies get too old, she tells me that recent changes might be missing.

She also points out when two events overlap.

## Changing my calendar

| What I ask for | What happens |
|---|---|
| Add an event | The script makes a small calendar file with one event and uses Proton's Import button |
| Delete events | It finds each event on the page, opens it, and checks the title and the calendar before deleting |
| Move an event | It adds the event at the new time first, then deletes the old one |

All three need my approval.

Deleting is the one I was most careful with:

- She's told to list exactly what would be deleted and ask me before she starts.
- If more than 15 events match, the tool refuses and asks for something narrower.
- If an event repeats, only that one day is deleted unless I ask for the whole series.
- If the script can't tell which option to pick, it stops and deletes nothing.

Moving adds first on purpose so if something fails halfway I will end up with two copies instead of none.

## What broke or had to change

- **Imported events had no reminders.** Proton doesn't add a calendar's default reminders to events you import. The script now reads each calendar's settings and writes the reminders into the event itself.
- **Proton shortens event titles.** In the week view, a long title can turn into "…", so the script couldn't search by name. It finds the event by its time, then opens it to check the full title.
- **The export page wasn't laid out how I expected.** The script couldn't find the menu for choosing a calendar until I had it save an outline of the page and looked at what was really there.
- **Some calendars can't be exported.** Proton doesn't export calendars you subscribe to, like holidays. Canvas comes straight from Canvas instead.

## Compromises

- If Proton changes its website, this can break. The script is built to stop and say so instead of guessing.
- A change I make on my phone can take about 20 minutes to reach Athena.
- When she moves an event, its notes don't come along.
- When the saved sign-in expires, I have to sign in again on my laptop.

