# Campaign workflow: Venue-Sales-Concierge

Built in **Kipps → Campaign → Workflow Setup**.

```
[Guest chat ends] → [Save booking details] → [How serious is this guest?]
                                                 ├─ HOT ──────► [Hand over to the manager]
                                                 ├─ UNKNOWN ──► [Hand over to the manager]
                                                 ├─ WARM ─────► [Follow-up reminder for manager]
                                                 └─ COLD ─────► [Follow-up reminder for manager]
```

## 1. Guest chat ends (Trigger: WhatsApp Conversation End)

AI condition:
> The person asked about a room booking, a resort stay, a wedding, a party or any event at the venue.

So random chats don't start the workflow.

## 2. Save booking details (Create / Update Variable, scope: Contact)

Variables: `event_type`, `event_date`, `guest_count`, `budget`, `site_visit_time`, `preferred_language`

Extraction prompt:
> Read the WhatsApp chat with the guest and pull out: event_type (room stay, wedding, birthday, corporate event, etc), event_date, guest_count (a number), budget (with currency), site_visit_time (the date and time they agreed to visit, or 'none'), and preferred_language (the language they wrote in, e.g. English, Hindi, Hinglish). If something was not mentioned, write 'unknown'. Do not guess.

These are saved on the guest's contact in Kipps Contacts.

## 3. How serious is this guest? (Lead Qualification)

Prompt:
> You are scoring a guest enquiry for a hotel, resort or wedding venue.
> HOT: they gave a date and a guest count, their budget fits our packages, and they booked a site visit or asked to talk to the manager, or they asked for something special the bot can't handle (custom decor, big discount, complaint).
> WARM: they are interested and shared some details but did not book a visit yet.
> COLD: they only asked about prices or said they are just looking, with no date.
> UNKNOWN: the chat was too short or not about a booking.

"Save result to lead" is on, so `lead_status` (HOT/WARM/COLD/UNKNOWN) and `lead_score` are stored.

## 4. Hand over to the manager (WhatsApp Notification)

- Sent from: the Kipps.AI number
- Template: `account_event_alert_v1`
- Alert: `Venue guest needs the manager`
- Details: `{{full_name}} ({{phone_number}}) is a hot venue lead and needs a human now. Open the Kipps Inbox and take over the chat.`
- Notify: the manager's WhatsApp number

## 5. Follow-up reminder for manager (WhatsApp Notification)

- Sent from: the Kipps.AI number
- Template: `account_event_alert_v1`
- Alert: `Warm venue lead to follow up`
- Details: `{{full_name}} ({{phone_number}}) is interested but has not booked a site visit yet. Send them a friendly follow-up from the Kipps Inbox and offer a free visit or video call.`
- Notify: the manager's WhatsApp number

I first planned a WhatsApp Template (`site_visit_followup`) sent straight to the guest, but my new WhatsApp Business account is restricted by Meta, so the template wasn't approved in time. The in-chat follow-up from Meera (after 3 minutes of silence) still reaches out to the guest directly.

The campaign is set to Start Immediately. Kipps sends workflow WhatsApp messages only between 9 AM and 8 PM in the campaign time zone (Asia/Kolkata).
