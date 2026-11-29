# Playbook — AI-assisted IT Service Desk for Hotels

**Live demo:** https://centerdata27.github.io/playbook-service-desk/

Playbook is a service desk prototype built for hotel IT teams. It takes an incoming ticket ("Room 1412 TV shows *No signal*"), matches it against device notes and past fixes, and suggests the fix steps, the priority, and who to escalate to. Every ticket the team resolves is added back to the knowledge base, so it gets more useful each shift.

I built it from my own experience supporting hotel and hospital IT: the same issues come up again and again (TV inputs, guest Wi-Fi captive portals, keycard encoders, frozen POS terminals during dinner service), and the fix usually lives in someone's head or in a PDF nobody opens.

> All tickets, locations and device notes in the demo are sample data. No real property, guest or company data is used.

## Features

- **Ticket queue** with search and filters for priority, status and department
- **Live SLA timers** per priority (P1 30 min · P2 2 h · P3 8 h · P4 24 h), with warnings and breach flags
- **Suggested fixes:** numbered steps, likely cause, escalation path, confidence score and the source notes used
- **AI mode** (when hosted on Claude): sends the ticket plus the top matching notes to an LLM and gets back structured JSON (priority, category, steps, escalation, sources)
- **Knowledge base matching** (works anywhere, no API key): weighted keyword retrieval over device notes and past fixes
- **Learning loop:** resolution notes become new "past fix" entries automatically
- **Create & forward:** log tickets for other departments (Engineering, Housekeeping, Security, F&B…), with a ready-to-copy handoff message, re-routing and status tracking
- **Activity log** on every ticket: logged, assigned, forwarded, status changes, resolved
- **KPI strip:** open tickets, open P1s, SLA breaches, resolved, SLA met %
- Keyboard navigation in the queue, light and dark mode, and a mobile layout

## How it works

```
ticket text ──► tokenize ──► score against knowledge base (keywords ×3, body ×1)
                                  │
                                  ▼
                       top matches as context
                                  │
             ┌────────────────────┴────────────────────┐
             ▼                                         ▼
   AI mode: LLM returns JSON                Demo mode: steps built from
   {priority, steps, escalate,              the best matching note
    confidence, sources}
             └────────────────────┬────────────────────┘
                                  ▼
               engineer resolves ──► fix saved as a new note
```

It's one self-contained `index.html` file (vanilla JavaScript, no build step). State is saved in the browser's `localStorage`.

## Run it locally

```bash
git clone https://github.com/centerdata27/playbook-service-desk.git
cd playbook-service-desk
open index.html   # or: python3 -m http.server and visit localhost:8000
```

## Roadmap

- Python (FastAPI) backend with a shared ticket database, so each department head sees their own queue
- Ingest real device manuals (PDF) and years of ticket history with embeddings-based search
- Email / Microsoft Teams notifications when tickets are forwarded
- Per-department dashboards and time-to-resolve reporting

## Author

**Kevin Delacruz** — IT support and full-stack engineer, Brooklyn, NY
[LinkedIn](https://www.linkedin.com/in/kdela3) · [GitHub](https://github.com/centerdata27)

## License

MIT
