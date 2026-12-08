# Lead Follow-Up Pipeline (GoHighLevel / n8n)

An n8n workflow that mirrors a GoHighLevel lead follow-up pipeline: a landing page form submit creates a GHL contact, sends SMS and email replies, waits one day, sends a reminder if the lead has not booked, and moves them to the booking stage.

## How it works

```
Landing Page Form Webhook
  → Normalize Contact
  → Create GHL Contact
  → Capture Contact ID
  → Send SMS Reply ─┐
  → Send Email Reply ┘
  → Wait 1 Day
  → Check Booking Status
  → Already Booked?
      ├─ No  → Send Reminder SMS → Move to Booking Stage → Tag as Booked
      └─ Yes → Tag Already Booked
```

1. **Webhook** — accepts `POST /webhook/ghl-lead-form` from your landing page
2. **Create GHL Contact** — creates the contact in GoHighLevel via Contacts API v2
3. **Immediate replies** — SMS + email thanking the lead and linking your booking page
4. **Wait 1 Day** — n8n wait node
5. **Check Booking Status** — reads GHL opportunities for the contact
6. **Not booked yet** — sends a reminder SMS, creates/moves an opportunity to the booking stage, and tags the contact `booked`
7. **Already booked** — tags `already-booked` and stops

## Import

1. Open n8n → **Workflows → Import from File**
2. Select `workflow.json`
3. Set environment variables (below)
4. Activate and point your landing page form at the webhook URL

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `GHL_API_KEY` | Yes | GoHighLevel API key (v2) |
| `GHL_FROM_EMAIL` | No | From address for the reply email |
| `GHL_REPLY_TO` | No | Reply-to address |
| `GHL_PIPELINE_ID` | Yes* | GHL pipeline ID (*for moving to booking stage) |
| `GHL_STAGE_BOOKING_ID` | Yes* | Stage ID for “Booking” in that pipeline |
| `BOOKING_LINK` | No | Calendly / booking URL used in messages |

## Example payload

```json
{
  "firstName": "Sara",
  "lastName": "Ahmed",
  "email": "sara@example.com",
  "phone": "+92 321 9876543",
  "source": "facebook-ad",
  "campaign": "clinic-landing",
  "message": "Interested in a free consultation",
  "interestedIn": "Consultation"
}
```

## Tech stack

- n8n (workflow engine)
- GoHighLevel Contacts / Messages / Opportunities API (`2021-07-28`)

## License

MIT
