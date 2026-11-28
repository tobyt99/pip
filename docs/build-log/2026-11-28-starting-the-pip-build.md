# 28 Nov 2026: Starting the Pip build

## What I tried

Before changing any code, I wanted to know what Nod can already do. I read its docs and source (as of commit `4178ac0`) against four things I want from Pip:

1. Its own email and phone number
2. A consistent persona
3. Creating and managing its own accounts, with two-factor
4. Grouping work into projects

## What worked

More than I expected is built in:

- **Email:** Pip's own Gmail connects through Nod's Apps page, and Nod checks it for new mail.
- **SMS:** Nod only accepts Telegram messages from my paired account, so n8n can't post into that chat. Instead, n8n will forward each text to Pip's Gmail, and a Nod *standing instruction* says what to do with it. The SMS arrives as untrusted data, so a stranger's text can't instruct Pip.
- **Persona:** tone and email signature go in memory. *When to ask first* goes in Nod's **rules**, which the server enforces, not just the model.
- **Procedures:** you can add an *overlay* to one of Nod's built-in skill guides without editing the shipped file.

## What surprised me

- **SMS and email codes are off-limits by design.** Nod never lets the model see a one-time code. It even hides incoming emails that contain codes or magic links. Codes from an authenticator app work fully, because Vault enters them without the model seeing them. So the plan changed: Pip should prefer authenticator-app two-factor wherever a site offers it.
- **Pip can't save its own new logins to Vault.** Only I can. That's one manual step per account, and it's the price of keeping passwords away from the model.
- **The system prompt opens with "You are Nod."** A memory note can ask it to go by Pip, but a guaranteed rename is a one-line code change.
- **There's no project grouping.** It's one conversation and one memory per owner.

## Next

- Inspect the live install on the Mac mini.
- Wire up the SMS → n8n → Gmail route.
- Write Pip's rules and persona notes.
