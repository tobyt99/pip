# 29 Nov 2026: SMS on Pip's phone

## What I tried

Pip already answers WhatsApp on an old Android phone with its own SIM. The same number gets ordinary texts too: people who don't use WhatsApp, and the verification codes Pip will need when it signs up for its own accounts. I wanted those texts in n8n, and a way for n8n to send them.

I picked [SMS Gate](https://sms-gate.app) (open source, Apache 2.0). It turns an Android phone into a small HTTP server: n8n asks it to send a text with one HTTP request, and it posts incoming texts to a webhook. It runs in **Local Server** mode, so the API stays on my home network and nothing goes through SMS Gate's cloud.

This entry covers installing it and testing it from the Mac mini. The n8n side comes next.

## How it fits together (once the n8n side is built)

```
Sender ─ SMS ─ Pip's phone (SMS Gate, Local Server, home network only)
                 │ webhook (to be added)            ▲ HTTP + basic auth
                 ▼                                   │
           n8n: Ingress SMS ─→ code lane (OTPs) / people lane ─→ Responder ─→ Send
```

## What worked

- **The install was quick.** The APK came from the project's GitHub releases page and installed on an old Moto G5. I granted the SMS permissions, turned off the old forwarding app so texts aren't handled twice, and switched on Local Server.
- **Both directions worked first time once the login was right.** A text I sent to Pip's number showed up in SMS Gate. A single HTTP request from the Mac mini sent "Test from Pip" to my mobile. It went from Pending to Processed to Sent in under a second and arrived straight away.
- **The password never went through chat.** A small script asked for the login in my terminal and piped it over SSH into a file on the Mac mini that only my user can read. Claude used that file for every test without seeing the password. The n8n credential will be made from the same file.

## What surprised me

- **The login shown in the app didn't work.** Every call with it got a 401, from both machines. I checked the saved file: plain letters and digits, so nothing was being mangled. Setting a new password in the app's Local Server settings fixed it straight away. I never found out why the original one failed, so if you're setting this up and get a 401, try that first.
- **The health check needs no login.** `/health` answers anyone on the home network with battery level, charging state and failed-message count. That's handy for monitoring and harmless on my network, but worth knowing.
- **RCS gets in the way.** Google Messages sends RCS "chats" between phones that support them, and those never arrive as SMS, so SMS Gate can't see them. RCS has to be off on Pip's phone for people texting from smartphones to reach the front desk.
- **Silencing the phone is safe.** Do Not Disturb hides alerts but doesn't stop SMS Gate. The one notification that must stay is SMS Gate's own "running" one, which keeps Android from shutting the app down.

## Still to do on the phone

- Battery setting for SMS Gate: Unrestricted.
- Keep it on a charger. The health check still says it isn't charging.
- A fixed address for the phone on the router, so n8n can always find it.

## Next

- The n8n side: an SMS ingress that sorts verification codes from people, a short plain-text reply style for SMS, and an SMS branch in the Send workflow.
- A tool for Pip in Nod that fetches the latest verification code, so it can finish sign-ups on its own.
- The webhook needs HTTPS, so it will use the public n8n address with a signing key, the same way the WhatsApp webhook is checked.
