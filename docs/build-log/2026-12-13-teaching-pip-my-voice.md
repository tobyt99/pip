# 13 Dec 2026: Teaching Pip to write like me

## What I tried

I want Pip to draft LinkedIn posts that sound like me. My usual route is a voice note on a dog walk, so the job is turning a rambling recording into a short post without losing how I actually talk.

I already had a long voice guide, built from my typed corrections to drafts, a few voice-note transcripts, meeting transcripts and posts I'd approved. It ended with a list of open questions. I answered them, and the answers became the rules at the top of a skill called `toby-voice`:

- paragraphs of one to three sentences, no staircase of one-line paragraphs;
- "right?" at most once per post;
- no spaced hyphens, ever;
- no swearing, even when it's in the voice note;
- humour only when it's my own line;
- ask me before naming any company or person.

I also gave it my two best-performing posts as examples of the shape that works.

## What worked

- **One file.** The skill is a single `SKILL.md` in this repo, in the same format other agents use. The rules come first, then the process for turning a voice note into a post, then the evidence for how I sound.
- **Rules above evidence.** The guide quotes me swearing and saying "right?" constantly, because that's how I talk. The rules say what the page gets. Putting them first, and saying they win, stops the evidence being read as permission.

## What surprised me

- **Nod learned to import skills three days ago.** When I first mapped Nod, a skill I wrote went into its memory like one it had learned, capped at 6,000 characters. That's how my older, shorter style guide went in. A release on 10 December added skills from other agents: paste one in Settings, or send Pip a link to a `SKILL.md` on GitHub. These hold up to 20,000 characters, and Pip can check the link for updates. My guide fits, with room to spare.
- **Only the one file comes over.** The skill format allows a `references` folder beside `SKILL.md`, and I'd planned to keep the full guide there. Nod's import keeps the `SKILL.md` text and notes any other files as not added. So everything Pip needs has to be in that one file.
- **A voice guide is personal data.** Mine was built from meeting transcripts and private voice notes. Before it went into a public repo I took out place names, the companies I'd mentioned in passing, my meeting statistics and the quotes with swearing in them. What's left is how I write, not what I said to whom.

## Next

- Upgrade Nod, forget the older style overlay (it has the same name, and Nod won't add a second skill called `toby-voice`), then import the new one from its GitHub link. My weekly drift check now looks for the imported skill instead of the overlay.
- Give Pip a real voice note and see whether the draft passes my own rules. The first test is simple: no spaced hyphens.
