# 30 Nov 2026: One voice for Pip

## What I tried

Pip now talks in several places: the WhatsApp and SMS front desk, the morning temperature post to the family group, and Telegram chats with me through Nod. Each one had its own idea of how Pip sounds, written into a prompt or a config row. I wanted one written description of Pip's voice that everything reads from, so a change in one place shows up everywhere.

The idea is one person with two registers. Pip is relaxed and a bit cheeky with me and the family, and warm and professional with anyone outside. There is also a third voice that isn't Pip at all: mine, for drafts Pip writes that go out under my name.

## How it fits together

```
pip-config (git, on the Mac mini)
  core.md              who Pip is, read by everything
  registers/           internal | client
  personas/as-toby.md  my voice, for drafts sent as me
  channels/            per-channel notes
        │
        ├── n8n: mounted read-only, read on every run
        └── Nod: synced into memory notes (no persona file)
```

## What worked

- **A plain folder of Markdown files in git.** Separate files beat one long document with sections. n8n reads exactly the file it needs without any parsing, and a diff shows exactly which register changed.
- **A read-only mount into n8n.** n8n reads the files at run time, so an edit takes effect on the next run with no restart. Read-only means a workflow can't change the guide, even by mistake.

## What surprised me

- **Nod has no persona file.** I had planned to mount the same folder into Nod. Reading Nod's source showed nothing in its system prompt reads a file the owner supplies. What Nod does load on every turn is its saved memory, so Pip's voice goes in as a few preference notes, and my longer style goes in as a skill overlay. The git folder stays the source, with a sync step and a weekly drift check.
- **n8n's file-access setting covers every file node.** Allowing the new folder means listing it next to the existing default, or every other file node loses access. It was unset on my box, so I listed the default folder and the new one together.
- **Docker Compose only passes the variables you list.** Putting the setting in the `.env` file did nothing until the compose file passed it through to the container.
- **Job rules stay out of the voice.** The front desk has rules like "take messages only, never commit me to anything". Those are about what a workflow may do, not how Pip sounds, so they stay with the workflow and not in the shared guide.

## The n8n side

n8n now has a small sub-workflow that every Pip workflow can call. You tell it the register (internal, client, or my own voice) and optionally the channel, and it returns the joined text. If a file is missing it fails loudly. A Pip with no personality that still sends messages would be worse than one that stops.

The front desk was the first to switch. Its old prompt mixed two things: how Pip sounds, and what the front desk is allowed to do. I split them. The voice comes from the shared guide, and the job rules ("take messages only, never commit me, business goes to email") stay in the front desk's own config.

Before switching, I ran the old front desk against two made-up conversations, then ran the new one against the same two. Nothing was sent to anyone; the test only looks at what Pip would have said.

## What the regression test caught

The new version stopped telling business contacts to use my work email. Two runs out of two. The shared client voice says Pip must never share my details, and the model counted my business email as one of those. The two rules disagreed and the stricter one won. One sentence in the job rules settled it: the business address is public and Pip should always give it for work matters. The next run got it right, and the fix needed no redeploy because the rules are read at run time.

That's the risk of splitting a prompt in two. Each half reads fine on its own, and the conflict only shows when they meet. A before-and-after test on the same inputs is the cheapest way I know to catch it.

Then the real test: I sent Pip's WhatsApp number a question about energy prices, the kind of message a stranger might send. Pip declined to quote a price, offered to pass it on and gave my work email. That's what the rules ask for, in the client voice.

## The Nod side

Nod has no persona file, so Pip's voice went in as seven short preference notes, imported in one go. Nod also had a note on "my" writing style, learned from email. It described someone who writes in emphatic capitals and signs off with affectionate shorthand. That might be how I write to family, but it isn't how I write for work. I replaced it with a short version and marked it as mine, so Nod's email learning won't overwrite it.

My full style guide went in as a skill overlay on Nod's writing guide. I asked Pip to save it with exactly the text I gave. Pip replied that it had. It hadn't. Nod passes every skill Pip saves through a second model that tidies it and strips personal details, and that model had turned "how Toby writes" into a generic "drafting in a writer's style", with my name and the line that keeps Pip's own voice out removed. Saving it again as the owner, through the same route the Settings page uses, skips that step and locks the skill. It now matches the file exactly.

The lesson: when an assistant says "saved exactly as you gave it", check. The assistant can only report what it asked for, not what a later step did to it.

Then I asked Pip to reply to a real email. It noticed I'd already answered, drafted a short follow-up instead, opened with the first name, used my "Could you let me know…" and closed "Many thanks, Toby". It was a little stiffer than I'd have written, but recognisably me, and it sent nothing.

## Proving the loop

I added one throwaway line to the core file, "end every message with the word Righto", committed it, and watched where it turned up.

- n8n read it on the next run, with no restart. The line was in the voice text and in the front desk's system prompt within seconds of the commit.
- The front desk model didn't follow it, though. Neither test reply ended with "Righto." The line sat at the top of a long prompt full of job rules and a strict reply format, and a small model gave it no weight. Plumbing fine, emphasis weak. A rule that must hold belongs in the front desk's own rules, not in the shared voice.
- Nod picked up the same line as a memory note. I asked Pip "What's on tomorrow?" on Telegram and the final answer ended "…not a verified TeamUp booking. Righto." The "I'll check" holding message before it didn't, and nor did the reply to the message before. One in three, but the one that mattered.
- Then I reverted both: a git revert, so the file matches the first commit, and the note removed from Nod.

So a change in one place does reach both systems. Whether the model honours it depends on where the line sits and how much else is shouting.

## Keeping it honest

n8n reads the folder directly, so it can't drift. Nod holds a copy, and copies drift: Pip can learn a new "Pip's voice" note from a chat, the email learner can rewrite my style note, or someone can edit the overlay in Settings and forget the file.

So n8n now checks Nod once a week, on Monday morning. It reads the two files Nod should mirror and asks Nod for its memory. It checks four things:

- every voice line in the file is a Confirmed note, word for word;
- there are no extra "Pip's…" notes that aren't in the file;
- my short style note is still marked as mine, so email learning can't replace it;
- the style overlay matches the file exactly and is still locked.

If all four pass, nothing happens. If any fails, I get one Telegram listing what differs, down to the first line where the overlay and the file part ways. I tested both paths: a clean run sent nothing, and a dummy "Pip" note I added to Nod produced the message within a second.

Two details mattered. Nod's access token lives in an n8n credential, encrypted, and was copied there on the server without ever being printed. And each run holds a full copy of Nod's memory, so successful runs aren't saved in n8n's history. The Telegram is the record when something's wrong.

## Next

- The morning temperature post stays a plain template. It's numbers in a fixed format, so a model would add cost and risk and nothing I need.
- Must-follow rules for the front desk go in its own rules, not the shared voice. The Righto test showed a small model under a long prompt doesn't weigh a single style line.
