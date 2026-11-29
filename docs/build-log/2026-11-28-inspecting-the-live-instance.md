# 28 Nov 2026: Inspecting the live instance

## What I tried

The [first entry](2026-11-28-starting-the-pip-build.md) was a paper exercise: Nod's docs and source against what I want from Pip. This time I checked the running install on the Mac mini. Claude Code on my laptop connected over SSH and looked at the containers, the config and Nod's Postgres database, read-only. I wanted to know:

- How Nod is installed, which version, and whether the box has room to spare
- Which model it uses, and what it's allowed to spend
- Which accounts are connected
- What's in memory, learned skills and Vault
- Whether proactivity is switched on

## What I found

**The box is nearly idle.** The 2018 Mac mini (6-core i5, 32 GB) runs Ubuntu 26.04 with the T2 kernel. Nine containers are up: Nod's server, browser, workspace, workspace network, runtime and Postgres, my n8n with its own Postgres, and a Cloudflare tunnel. Together they use about 1.3 GB of RAM, with 28 GB still available, and 32 GB of the 400 GB disk. There's plenty of room for a second Nod instance for someone else in the family.

**Nod is a clean source build.** It's built from commit `4178ac0` with no local edits, and runs under Docker Compose. Nothing is exposed on the router: the tunnel is the only way in. Nod's own token protects it. I didn't put Cloudflare Access in front, because Access breaks the desktop app. The n8n editor *is* behind Access, with a bypass for webhook paths.

| Setting | What's there |
| --- | --- |
| Model | OpenAI subscription, medium effort |
| Spending limits | $200 a month, $5 per task |
| Connected apps | Five, through Composio: three Gmail accounts (Pip's own and two of mine), plus my Outlook and SharePoint |
| Telegram | Paired and working |
| Memory | Two notes: `about/onboarding` and `preferences/writing-style` |
| Learned skills | None yet |
| Tasks | Two done: an email triage and a LinkedIn sign-in check |
| Vault | One login, one app grant |
| Proactivity | Paused, with quiet hours 22:00 to 08:00 |

## What I changed

Two settings, through the same API the Settings screen uses, so they count as my words:

- **Standing instruction**, deliberately minimal: Pip's name, that it works for me, and its own email address.
- **Rules**, which the server enforces:
    - Ask before creating an account, paying for anything, or emailing anyone new.
    - Never send from my accounts without asking. Pip uses its own Gmail and signs as Pip.
    - Prefer authenticator-app (TOTP) two-factor over SMS or email codes.

## What surprised me

- **Memory isn't a file.** I expected a Markdown file in the workspace. It's one JSON document in Postgres, with each note's history kept: both notes have already been rewritten once, and the old versions are archived as "superseded".
- **Pip learned my writing style, not its own.** Nod writes a `preferences/writing-style` note from a Gmail account's sent mail when it connects. Mine connected six minutes before Pip's, so the note describes how *I* write. I'll overwrite it.
- **Connecting an account means Pip reads it.** The first task I gave it, "review recent emails that need a reply", read all four inboxes, mine included. The rules stop Pip sending from my accounts, but nothing stops it reading them. I need to decide whether Pip should see my mail at all.
- **Gmail is polled, not pushed.** No connection has push triggers on, so Nod checks for new mail on a timer. That's fine for email, but it will add delay to the SMS route.
- **Vault works the way the docs say.** The one login in it is mine for LinkedIn. Pip checked it could reach the site, then the login went into Vault through the manual save step, not by Pip writing it there.
- **The API checks where requests come from.** Calling Nod's API from the server itself returns 403 "This host is not permitted" unless the request carries the public URL in its `Host` and `Origin` headers as well as the token. That's sensible, but it isn't in the docs.
- **Proactivity ships paused.** The standing instruction won't do anything with new mail until I switch it on.

## Next

- Overwrite the writing-style note so Pip sounds like Pip.
- Decide whether to disconnect my own accounts.
- Turn proactivity on.
- Build the SMS route: phone → n8n → Pip's Gmail.
- Back up Nod's Vault key somewhere off the Mac mini, since Vault can't be restored without it.
