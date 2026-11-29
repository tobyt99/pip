# 29 Nov 2026: A WhatsApp front desk for Pip

## What I tried

Pip's email signature carries a mobile number, so anyone can message it. I wanted that number on WhatsApp, answered politely, without letting strangers anywhere near Nod. The design I settled on is a **front desk** in my personal n8n:

- Strangers only ever talk to one small LLM step that has no tools, no memory and no data about me. It can only acknowledge a message, ask for what's missing (name, what it's about, how urgent, how to reply) and say I'll get back to them.
- I get a one-line Telegram summary from a separate alerts bot.
- Pip in Nod reads those conversations and sends messages through an MCP server, but only when I ask.

WhatsApp comes from [WAHA](https://waha.devlike.pro), an unofficial WhatsApp HTTP API, linked to an old Android phone with Pip's SIM in it, the same way WhatsApp Web links to a phone.

## How it fits together

```
Pip's phone ─ WhatsApp ─ WAHA (Docker, loopback only)
                           │ signed webhook
                           ▼
              n8n: Ingress → Responder (Claude Haiku, no tools) → Send → WAHA
                           └→ Notify → Telegram alerts bot → me
Nod (Pip) ─ MCP (internal Docker network) → n8n: fd_inbox, fd_thread, fd_contact, fd_send → Send
```

| Piece | Job |
|---|---|
| Ingress | Checks the request really came from WAHA, drops groups, status updates and Pip's own messages, saves the contact and message, waits 15 seconds so a burst of messages gets one reply |
| Responder | One Claude Haiku call with the "Pip Professional" persona; returns a reply, a summary, a category and whether to tell me |
| Send | The only way out: rate limits, a "typing…" indicator, a human-like pause, and a log of every message |
| Notify | Telegram summary from the alerts bot |
| MCP | Four tools for Pip in Nod: inbox, thread, contact details, send |
| Health check | Every 15 minutes; tells me on Telegram if the WhatsApp session drops |

## What worked

- **WAHA was easy to run privately.** It listens on loopback only and shares a Docker network with n8n and nothing else, so Nod can't reach it directly and the tunnel has no route to it. The browser-free engine (GOWS) is now in the free edition.
- **The first real round trip.** I messaged Pip's number from my phone. Thirty-nine seconds later, after "typing…", Pip introduced itself as my AI assistant, politely declined to say what I was working on, and asked who I was and what it was about. When I answered, the Telegram summary arrived.
- **Nod's trust check does the hard part.** Asking Pip on Telegram to "WhatsApp TobyT to say the test worked" sent the message without asking me, because my words covered it. The same tool called because of something a stranger wrote would wait for my yes.
- **Rate limits and pauses live in one place.** Whether the reply comes from the front desk or from Pip in Nod, it goes through the same Send workflow.

## What surprised me

- **n8n webhooks are public by default here.** My Cloudflare setup bypasses Access for `/webhook`, so anyone who guessed the path could post fake "messages". WAHA can sign each webhook with an HMAC key, so the first thing Ingress does is check that signature, and that it's less than 10 minutes old. A forged request is dropped before anything is saved. The MCP path is blocked at Cloudflare entirely; Nod reaches it over the internal Docker network.
- **One n8n option silently cancels another.** I needed the raw request body to check the signature. With "No response body" switched on, "Raw body" is quietly ignored.
- **WhatsApp hides phone numbers now.** Senders arrive as `@lid` privacy ids, not numbers. Replies go to that id; the actual number is in a separate field.
- **The first message after linking couldn't be decrypted.** WhatsApp sends encryption keys lazily. The second message was fine.
- **Haiku's "thinking" ate its token budget.** One reply came back cut off mid-JSON, using all 700 allowed tokens for about 100 visible ones. Turning thinking off fixed it (124 tokens, 1.4 seconds), and the parser now salvages a cut-off answer instead of failing.
- **The persona held.** When I said "I'm Toby", the summary recorded "said they are Toby, unverified". That's the right level of suspicion for a public number.

## Housekeeping

- Nightly backup of the WhatsApp session and the front desk secrets, 14 days kept. It's on the same disk for now.
- Every front desk workflow sends failures to the error alert workflow I built for the Microsoft 365 tools.
- No secrets in chat: keys were generated on the server and moved into n8n and Nod from there.

## Next

- An injection test from a second phone: someone trying to talk the front desk into breaking its rules.
- Copy the backups off the Mac mini.
- SMS through the same tables, once I've picked an Android app that can send texts over HTTP.
- After a few weeks, read the categories to see what people actually want from Pip before adding anything like calendar availability.
