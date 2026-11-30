# Playbook — AI-assisted IT Service Desk for Hotels

**Live demo:** https://centerdata27.github.io/playbook-service-desk/

**How it works (code walkthrough):** https://centerdata27.github.io/playbook-service-desk/how-it-works.html

**Companion app:** [InTell](https://github.com/centerdata27/intell-guest-requests) ([live demo](https://centerdata27.github.io/intell-guest-requests/)): guests type any request and InTell routes it. IT requests become Playbook tickets. It also opens inside Playbook from the **Guest requests** tab.

**Integration hub:** [Switchboard](https://github.com/centerdata27/switchboard-hotel-integrations) ([live demo](https://centerdata27.github.io/switchboard-hotel-integrations/)) connects the hotel's PMS, work-order tool, IT inbox and smart devices, merges duplicate reports, and sends IT incidents to Playbook as tickets.

Playbook is a service desk prototype built for hotel IT teams. It takes an incoming ticket ("Room 1412 TV shows *No signal*"), matches it against device notes and past fixes, and suggests the fix steps, the priority, and who to escalate to. Every ticket the team resolves is added back to the knowledge base, so it gets more useful each shift.

I built it from my own experience supporting hotel and hospital IT: the same issues come up again and again (TV inputs, guest Wi-Fi captive portals, keycard encoders, frozen POS terminals during dinner service), and the fix usually lives in someone's head or in a PDF nobody opens.

> All tickets, locations and device notes in the demo are sample data. No real property, guest or company data is used.

## How Playbook, InTell and Switchboard work together

The three apps share one message bus, so a request can travel through all of them. On the live demos the bus runs in your browser (all three sites are on `centerdata27.github.io`, so they share local storage), and you can try the whole loop yourself with sample data:

1. **Guest asks in InTell.** Send "The TV won't turn on" on the [InTell demo](https://centerdata27.github.io/intell-guest-requests/). [Playbook](https://centerdata27.github.io/playbook-service-desk/) opens a ticket marked **via InTell**, and InTell shows that Playbook ticket number.
2. **IT fixes it in Playbook.** Resolve the ticket with a note. InTell marks the request done, and the guest gets a message in their own language: "Good news: your request has been taken care of."
3. **Switchboard feeds both.** Open the [Switchboard demo](https://centerdata27.github.io/switchboard-hotel-integrations/). Its merged incidents arrive as Playbook tickets (IT) or on InTell's team lanes (everything else). Running it again creates no duplicates, and each incident card shows its live status from Playbook.
4. **Playbook hands off to other teams.** Forward a ticket to Engineering, Housekeeping or Front Office, and it appears on that team's lane in InTell. Marking it done there closes it in Playbook.

| Event | Sent by | Meaning |
|---|---|---|
| `request.created` | InTell, Switchboard, Playbook (forwards) | A new request for a team: ref, room, summary, team, priority, language, source systems |
| `request.accepted` | Playbook | Playbook opened ticket `T-xxxx` for that ref |
| `request.status` | Playbook, InTell | Open, in progress or resolved, with the fix note |

Every app ignores a `ref` it has already seen, so repeated deliveries are safe. In production the browser bus would be replaced by webhooks or a message queue. The Python backends already speak HTTP to each other: InTell posts IT requests to `PLAYBOOK_API_URL`, and Switchboard posts to Playbook and to InTell's `/api/requests`.

A browser test (`tests/e2e_linked_apps.py` in the Switchboard repo) runs this loop end to end across all three apps: 16 checks.

## Features

- **Single sign-on (demo):** "Sign in with Microsoft" / "Sign in with Google" with role-based views: IT agents see everything, department heads see their own department's queue, staff can create and forward tickets. SSO is simulated in the demo; in production it would connect to Microsoft Entra ID or Google Workspace, with roles mapped from groups
- **Ticket queue** with search and filters for priority, status and department
- **Live SLA timers** per priority (P1 30 min · P2 2 h · P3 8 h · P4 24 h), with warnings and breach flags
- **Suggested fixes:** numbered steps, likely cause, escalation path, confidence score and the source notes used
- **AI mode** (when hosted on Claude): sends the ticket plus the top matching notes to an LLM and gets back structured JSON (priority, category, steps, escalation, sources)
- **Knowledge base matching** (works anywhere, no API key): weighted keyword retrieval over device notes and past fixes
- **One-click resolve:** "Resolved with suggested fix", or explain what you did instead; the queue updates the status right away, and resolved tickets can be reopened
- **Learning loop:** every resolution becomes a new "past fix", and notes confirmed by a one-click resolve rank higher in future matches
- **History tab:** resolved tickets with how each was fixed, who fixed it, time to resolve and SLA result, plus a live activity feed and stats (share resolved by suggestion, average time to resolve)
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

## Plugs into the systems a hotel already has

The demo runs on sample data, but Playbook is designed to sit **on top of** existing tools, not replace them. The hotel keeps its ticketing system and Playbook adds the triage and suggested fixes.

| Data Playbook needs | Where it already lives | How it gets in |
|---|---|---|
| Incoming tickets | ServiceNow, Jira Service Management, Freshservice, Zendesk, HotSOS-style hotel work-order tools, or a shared IT inbox | REST API polling or webhooks on new tickets; email parsing for inbox-based teams |
| Years of past fixes | Resolved tickets and their resolution notes in the same system | One-time export (API or CSV) indexed into the knowledge base, then kept in sync |
| Device notes and manuals | Vendor PDFs, SharePoint/OneDrive, internal wikis | Document ingestion and chunking for search |
| Locations and guests affected | Property management system (rooms, VIP flags) | Read-only lookup to set priority (for example a VIP in-house means P1) |
| Forwarding to other departments | Work-order and messaging tools (Engineering, Housekeeping), Microsoft Teams, email | Create the work order or send the handoff message through their API |

Suggestions get written back to the original ticket as an internal note, so staff keep working in the tool they already know.

## Run it locally

```bash
git clone https://github.com/centerdata27/playbook-service-desk.git
cd playbook-service-desk
open index.html   # or: python3 -m http.server and visit localhost:8000
```

## Roadmap

- First connector: pull tickets from an existing ticketing system's API and write suggestions back as internal notes
- Python (FastAPI) backend with a shared ticket database, so each department head sees their own queue
- Ingest real device manuals (PDF) and years of ticket history with embeddings-based search
- Email / Microsoft Teams notifications when tickets are forwarded
- Per-department dashboards and time-to-resolve reporting

## Author

**Kevin Delacruz** — IT support and full-stack engineer, Brooklyn, NY
[LinkedIn](https://www.linkedin.com/in/kdela3) · [GitHub](https://github.com/centerdata27)

## License

MIT
