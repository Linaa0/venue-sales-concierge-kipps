# Venue Sales Concierge on WhatsApp

My project for the **Kipps.AI Agentic AI Hackathon, Season 2** (Sales track).

It's a WhatsApp agent for hotels, resorts and wedding venues in India. A guest sends a message like "Hi, do you do weddings in February?", and the agent handles the rest: it chats with them, notes their details, books a site visit, follows up if they go quiet, and calls in the human manager when the lead is serious or the request is too tricky for a bot.

I built everything on Kipps.AI: the WhatsApp Agent, a campaign workflow and Kipps Contacts. There is no separate server.

## How it fits together

```mermaid
flowchart LR
    G["Guest on WhatsApp<br/>(English / Hindi / Hinglish)"] -->|messages| A["Kipps WhatsApp Agent<br/>'Meera'"]
    A -->|asks name, event, date,<br/>guests, budget| G
    A -->|books site visit or<br/>hands over| G
    A -. "goes quiet 3 min" .-> F1["AI follow-up<br/>(1 nudge)"]
    F1 -.-> G
    A -->|chat ends| T["Campaign trigger:<br/>WhatsApp conversation end"]
    T --> S["SAVE<br/>Create / Update Variable<br/>event_type, event_date, guest_count,<br/>budget, site_visit_time, language"]
    S -->|saved on contact| C[("Kipps Contacts (CMS)")]
    S --> Q{"DECIDE<br/>Lead Qualification<br/>HOT / WARM / COLD / UNKNOWN"}
    Q -->|HOT or UNKNOWN| N["ACTION: handover<br/>WhatsApp alert to manager"]
    N --> M["Events manager<br/>takes over in Kipps Inbox"]
    Q -->|WARM or COLD| W["FOLLOW-UP<br/>reminder to manager:<br/>follow up with this guest"]
    W --> M
    Q -->|lead_status + lead_score| C
```

## The problem

Venues get a lot of enquiries on WhatsApp, and most of them come in the evening or on weekends when nobody is at the desk. The same questions come up every time: what's the price, is this date free, how many people fit. By the time someone replies the next morning, the family has often already booked somewhere else.

On the other side, the sales manager wastes time on people who are "just checking prices" and sometimes misses the ones who were ready to book.

So I wanted an agent that:
- replies straight away, in the guest's preferred language (English, Hindi, Hinglish or another Indian language)
- collects the important details without a long form
- saves those details in Kipps Contacts so nothing gets lost
- decides how serious the guest is
- gets the manager involved only when it matters

## How it works

**1. The chat (Kipps WhatsApp Agent)**

The agent is called Meera, the front desk person for a demo resort, "Sunheri Bagh Resort" in Udaipur. Her instructions are in [`docs/agent-instructions.md`](docs/agent-instructions.md). She:
- greets the guest in English and Hindi and asks which language they prefer, then stays in that language for the whole chat (Hinglish, Marathi, Tamil and other Indian languages work too)
- asks one question at a time: name, type of event, date, number of guests, budget
- answers only from the venue facts I gave her (room prices, lawn, banquet hall, visiting hours), so she doesn't invent offers
- books a site visit and repeats the day and time back to the guest
- hands over to the manager for discounts, complaints, custom packages, big bookings, or when the guest asks for a person
- sends one gentle follow-up if the guest stops replying (the built-in "AI Follow-up When Customer Goes Quiet" setting, set to 3 minutes for the demo)

**2. The workflow (Kipps Campaign: `Venue-Sales-Concierge`)**

When the WhatsApp conversation ends, the campaign starts:

| Step | Kipps node | What it does |
|---|---|---|
| Trigger | WhatsApp Conversation End | Starts only if the chat was about a booking or an event |
| SAVE | Create / Update Variable (scope: Contact) | Pulls `event_type`, `event_date`, `guest_count`, `budget`, `site_visit_time` and `preferred_language` out of the chat and saves them on the contact in Kipps Contacts |
| DECIDE | Lead Qualification | Scores the guest HOT, WARM, COLD or UNKNOWN and saves `lead_status` and `lead_score` on the lead |
| ACTION (handover) | WhatsApp Notification | HOT and UNKNOWN guests: sends a WhatsApp alert to the manager with the guest's name and number, so they can take over the chat in the Kipps Inbox |
| FOLLOW-UP | WhatsApp Notification | WARM and COLD guests: sends the manager a reminder to follow up with this guest and offer a free site visit (Meera also sends her own follow-up in the chat if the guest goes quiet) |

How the scoring works:
- **HOT**: they gave a date and guest count and booked a visit or asked for the manager, or they need something only a human can handle
- **WARM**: they're interested and shared some details, but didn't book a visit yet
- **COLD**: they only asked about prices, with no date
- **UNKNOWN**: the chat was too short or not about a booking, so a human checks it

## Where each hackathon rule is covered

- **Both channels**: the WhatsApp Agent does the talking, and Kipps Contacts stores the guest's details, status and score.
- **At least 3 automated steps**: save the details, score the guest, then either hand over or follow up. On top of that there's the in-chat follow-up and the site visit booking.
- **Escalation / handover**: hot leads, complaints, discounts and big bookings go to a person, and the manager gets a WhatsApp alert.
- **Indian languages**: the guest chooses English or Hindi at the start (or just writes in Hinglish, Marathi, Tamil, Bengali and so on), and Meera keeps that language for every message, including the follow-up. The workflow saves `preferred_language` on the contact so the manager knows which language to use when they take over.

## How to set it up yourself

1. Create a free account on [Kipps.AI](https://app.kipps.ai).
2. Go to **Agent → Create WhatsApp Agent**, then paste the text from `docs/agent-instructions.md` into **Default Instructions**.
3. In the same agent, turn on **AI Follow-up When Customer Goes Quiet** and paste the follow-up text from the same file.
4. Under **WhatsApp Settings**, connect a WhatsApp Business number. Use a number that isn't on the normal WhatsApp app, and remember only your first number is free.
5. Go to **Campaign → Add Campaign → Workflow Setup** and rebuild the flow from the table above, or follow [`docs/workflow.md`](docs/workflow.md).
6. In the **WhatsApp Notification** nodes, put the manager's number (with country code) in "Notify these WhatsApp numbers".
7. Click **Start/Schedule → Start Immediately** so the campaign is active.
8. Message your WhatsApp number from another phone and chat like a guest.

## Known issue on demo day

I connected a brand new WhatsApp Business number on 23 December. Incoming messages reach Kipps and Meera writes her replies (you can see them in the Kipps Inbox in my video), but Meta restricted the new account until the business is verified, so outgoing delivery fails with error **131031 (Business account locked)**. The manager alerts are sent from the Kipps number instead of mine. Because of the same restriction, my guest follow-up template wasn't approved in time, so the workflow sends the manager a follow-up reminder instead. Kipps also only sends workflow WhatsApp messages between 9 AM and 8 PM India time.

## Folder layout

```
README.md                  this file
docs/agent-instructions.md the agent's prompt and follow-up text
docs/workflow.md           every node in the campaign and its settings
```

## What I'd add next

- A real availability calendar, so the agent can check if a date is free before offering it
- A voice call for HOT leads who don't answer the manager within an hour
- A daily summary on WhatsApp for the manager: new leads, visits booked, who needs a call

## About me

I'm Ishimwe Lina Assoumani, a student at Rwanda Coding Academy in Kigali (Software Programming and Embedded Development). This was my first time building an AI agent workflow on a no-code platform. I learned a lot about designing the conversation first and the automation second.

- GitHub: [Linaa0](https://github.com/Linaa0)
- LinkedIn: [ishimwe-l](https://linkedin.com/in/ishimwe-l-9593bb414)
- Email: linaaishimwe777@gmail.com
