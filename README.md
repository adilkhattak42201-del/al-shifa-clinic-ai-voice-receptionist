<p align="center">
  <img src="banner.svg" width="100%" alt="Al-Shifa Clinic AI Voice Receptionist — Ayesha, an AI voice agent in natural Pakistani Urdu, built with Vapi and n8n" />
</p>

# Al-Shifa Clinic AI Voice Receptionist

A production-style **n8n + Vapi** automation that gives **Al-Shifa Clinic** a 24/7 AI voice receptionist, **Ayesha**, who speaks **natural Pakistani Urdu**, answers clinic questions, and books appointments into **Google Calendar** and **Google Sheets**.

Ayesha never invents availability. A deterministic n8n backend reads real calendar data, validates clinic rules, and only then creates an appointment.

## Demo Video

<p align="center">
  <a href="images/al-shifa-voice-demo.mp4">
    <img src="images/vapi-dashboard.png" width="85%" alt="Watch the Al-Shifa voice receptionist demo" />
  </a>
</p>

<p align="center">
  <a href="images/al-shifa-voice-demo.mp4"><b>&#9654; Watch the full demo video</b></a>
  &nbsp;&middot;&nbsp; 4 min 18 sec &nbsp;&middot;&nbsp; Urdu voice call, appointment booking into Google Calendar &amp; Sheets
</p>

---

## Overview

Patients speak on a phone-style call in **Urdu, English, or a mix**. Ayesha greets them, answers clinic-hours and doctor questions, and — when they want an appointment — checks real slot availability, collects their details, confirms, and books. Every booking is logged with a reference code to Google Sheets and added as a Google Calendar event.

| | |
|---|---|
| **Clinic** | Al-Shifa Clinic |
| **Doctor** | Dr. Tariq Mahmood — General Physician |
| **AI Receptionist** | Ayesha |
| **Clinic hours** | Monday – Saturday, 4:00 PM – 9:00 PM |
| **Last appointment** | 8:40 PM |
| **Closed** | Sunday |
| **Appointment length** | 20 minutes |
| **Language** | Natural Pakistani Urdu (mirrors English too) |
| **Timezone** | Asia/Karachi (PKT, UTC+5) |

---

## Architecture / How It Works

```mermaid
flowchart LR
  P([Patient]) -->|mic · WebRTC| W[voice-widget.html]
  W --> V["Vapi Assistant 'Ayesha'"]
  V --> T["Transcriber · Deepgram Nova 3 (Urdu)"]
  V --> M["LLM · GPT-4.1 Mini"]
  V --> A["TTS · Clara (Pakistani Urdu)"]
  V -->|tool calls| N["n8n Webhook /webhook/vapi-clinic"]
  N --> C[Google Calendar]
  C --> N
  N --> S[Google Sheets]
  S --> N
  N -->|JSON result| V
```

**Conversation flow:** greet → full name → phone/WhatsApp (read back in groups, confirm) → reason → preferred day & time → `check_availability` → confirm → `book_appointment` → confirm + reference code + arrive 10 minutes early → warm close.

**n8n workflow** (`n8n-clinic-workflow.json`):

| Node | Purpose |
|---|---|
| Vapi Webhook | POST `/webhook/vapi-clinic`, header auth, respond via node |
| Parse Tool Call | Extracts `toolCallId`, `tool`, `args`, `vapiCallId` |
| Validate Request | Clinic rules (hours, Sunday, PKT, lead time, phone normalisation `03xx…` → `+92…`, ref code `CL-xxxxx`) |
| Is Valid? | Routes invalid requests straight back to Vapi |
| Get Day Events | Google Calendar events for the requested day |
| Compute Free Slots | Overlap check, all-day events blocked, 3 nearest free 20-minute slots |
| Book Now? | Only books on `book_appointment` + free |
| Create Appointment | Google Calendar event (summary `🩺 Name (CL-xxxxx)`) |
| Log to Google Sheets | Append booking row, **on error: continue** |
| Booking Confirmed | Reply `BOOKED … reference code …` |
| Respond to Vapi | `{"results":[{"toolCallId":…,"result":…}]}` |

**Clinic rules live in code, not the AI.** The `CFG` block in `Validate Request` (Mon–Sat, 4–9 PM, 20-min slots, Sunday closed, 30-min minimum lead, 30-day horizon) is enforced server-side, so the model cannot make up a free slot. `book_appointment` re-checks conflicts immediately before creating the event, so two callers can't book the same slot.

---

## Key Features

1. **Clinic Q&A in natural Urdu.** Answers clinic hours, doctor info, and Sunday closure in everyday Pakistani Urdu; mirrors English or mixed speech instantly.
2. **Off-hours protection.** Politely rejects requests outside 4–9 PM (e.g. 3:00 PM) and suggests valid evening slots (nearest free times, at most two at a time). Sundays are refused with the next open day.
3. **Full booking flow.** Checks real slot availability, collects patient **name, phone number, reason** (e.g. fever), reads details back, and **books the appointment** after explicit confirmation.
4. **Calendar + Sheets logging.** Creates a Google Calendar event **and** appends to a Google Sheet with `Ref`, `Patient Name`, `Phone`, `Reason`, `Date`, `Time`, `Language`, `Calendar Event ID`, `Vapi Call ID`, plus `Booked At`. Sheets outage never blocks a confirmed booking.
5. **No invented answers.** Never claims `BOOKED` unless the tool returned it; never invents free times.
6. **Medical safety.** Not a doctor; no diagnosis, medication, or home-remedy advice. Emergencies (chest pain, breathing trouble, heavy bleeding, stroke signs, self-harm…) → immediate **1122** / nearest hospital; booking paused.
7. **Privacy-minimal.** Collects only name, phone, reason, preferred time; no CNIC, address, or payment details.
8. **Embeddable widget.** Single-file `voice-widget.html` (`@vapi-ai/web`), teal/clinic branding, accessible button, transcript, Urdu status text.

---

## Screenshots

| | |
|---|---|
| **Vapi dashboard** — assistant configuration & metrics | ![Vapi dashboard](screenshots/01-vapi-dashboard.png) |
| **Urdu live call transcript — Part 1** | ![Call transcript part 1](screenshots/02-call-transcript-part1.png) |
| **Urdu live call transcript — Part 2** | ![Call transcript part 2](screenshots/03-call-transcript-part2.png) |
| **Booked appointments logged in Google Sheets** | ![Google Sheets records](screenshots/04-google-sheets-records.png) |
| **n8n workflow** | ![n8n workflow](screenshots/n8n-workflow.png) |

> Screenshot copies live in `screenshots/`; originals are preserved in `images/`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Voice + LLM orchestration | **Vapi** |
| Transcription (STT) | **Deepgram Nova 3** (Urdu) |
| Model | **GPT-4.1 Mini** |
| Voice (TTS) | **Clara** (Pakistani Urdu) |
| Automation | **n8n** (webhook + Code + IF + Google nodes) |
| Calendar | **Google Calendar** |
| Logging | **Google Sheets** |
| Web widget | **Vapi Web SDK** (`@vapi-ai/web`) |

> Model, transcriber and voice are configured in the **Vapi dashboard**. The shipped template in `vapi-tools.json` / `SETUP-GUIDE.md` uses `gpt-4o` + Azure `ur-PK` + `ur-PK-UzmaNeural` as defaults — set it to match your Vapi configuration.

---

## Project Structure

```text
al-shifa-clinic-ai-voice-receptionist/
├── banner.svg                  # professional repo banner
├── README.md
├── n8n-clinic-workflow.json    # importable n8n workflow
├── vapi-tools.json             # Vapi tool definitions (check_availability, book_appointment)
├── system-prompt.md            # Ayesha system prompt ("Ayesha — AI Voice Receptionist")
├── SETUP-GUIDE.md              # full n8n + Vapi + widget setup, checklist, testing
├── voice-widget.html           # embeddable web voice widget
├── screenshots/                # portfolio screenshots
│   ├── 01-vapi-dashboard.png
│   ├── 02-call-transcript-part1.png
│   ├── 03-call-transcript-part2.png
│   ├── 04-google-sheets-records.png
│   └── n8n-workflow.png
└── images/                     # original screenshots (unedited)
    ├── vapi-dashboard.png
    ├── chat1.png
    ├── chat2.png
    ├── excil-data.png
    └── n8n-workflow.png
```

---

## Setup / n8n & Vapi Configuration

See **[SETUP-GUIDE.md](SETUP-GUIDE.md)** for the complete, step-by-step guide. Summary:

### 1. n8n

1. **Import:** Workflows → Import from File → `n8n-clinic-workflow.json`.
2. **Credentials (no keys are shipped):**
   - Google Calendar OAuth2 (`Get Day Events`, `Create Appointment`); pick your clinic calendar (`primary` by default).
   - Google Sheets OAuth2; replace `PASTE_YOUR_SHEET_ID` with your sheet ID; tab `Appointments`.
3. **Sheet header row:** `Booked At | Ref | Patient Name | Phone | Reason | Date | Time | Language | Calendar Event ID | Vapi Call ID`
4. **Secure webhook:** `Vapi Webhook` → Header Auth `X-Clinic-Secret` → long random string; **n8n must be reachable over public HTTPS** (Vapi can't call localhost; use ngrok/Cloudflare Tunnel locally).
5. **Activate**; copy production URL `https://YOUR-N8N-DOMAIN/webhook/vapi-clinic`.

### 2. Vapi

1. **Tools:** create `check_availability` + `book_appointment` from `vapi-tools.json`; server URL `https://YOUR-N8N-DOMAIN/webhook/vapi-clinic`; header `X-Clinic-Secret: <same string>`.
2. **Assistant "Ayesha":** system prompt = `system-prompt.md` (fill `[BRACKETS]`; keep `{{"now" | date: …, "Asia/Karachi"}}`); first message = Urdu greeting; **attach both tools**; transcriber + voice per your Vapi dashboard; medical-safety + privacy rules included in the prompt.
3. **Never put the Vapi private key in a website.** Widget needs only `VAPI_PUBLIC_KEY` + `ASSISTANT_ID`.

### 3. Widget

Open `voice-widget.html`, set `VAPI_PUBLIC_KEY` + `ASSISTANT_ID`, serve over **HTTPS** (or localhost), and copy `#cv-root` + `<script type="module">` + styles into your site. Adjust `--cv-brand` / `--cv-brand-2`.

### 4. Verify (no voice needed)

```bash
curl -X POST https://YOUR-N8N-DOMAIN/webhook/vapi-clinic \
  -H "Content-Type: application/json" -H "X-Clinic-Secret: YOUR_SECRET" \
  -d '{"message":{"type":"tool-calls","call":{"id":"test"},
       "toolCallList":[{"id":"tc_1","type":"function","function":{
         "name":"book_appointment",
         "arguments":{"patient_name":"Ali Khan","phone":"03001234567","reason":"fever 3 days",
                      "date":"2026-11-24","time":"18:00","language":"ur"}}}]}}'
```

Run it twice — the second call should return `NOT_BOOKED` with alternatives. Off-hours (e.g. `15:00`) → `CLOSED`; Sunday → `CLOSED`. **Replace the test date with an upcoming Mon–Sat.** No real patient data in tests.

### Privacy & safety checklist

- No private emails, API keys, tokens, or secrets are included — `PASTE_YOUR_SHEET_ID`, `YOUR-N8N-DOMAIN`, `X-Clinic-Secret`, `YOUR_VAPI_PUBLIC_KEY`, `YOUR_ASSISTANT_ID` are placeholders.
- No real patient data in this repo. **Review every screenshot** for names/phone numbers before publishing; consider redacting patient cells in `screenshots/04-google-sheets-records.png`.
- Not medical advice; emergency → 1122 / hospital.
- AI receptionist for bookings only; site disclaimer recommended.

---

## Author

**Muhammad Adil** — AI & Data Science, Karachi
[GitHub](https://github.com/adilkhattak42201-del) · [LinkedIn](https://www.linkedin.com/in/muhammad-adil-744b2a35a/)
