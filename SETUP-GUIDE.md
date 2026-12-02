# AI Doctor Voice Receptionist — Setup Guide
**Stack:** Website widget → Vapi (voice + LLM) → n8n webhook → Google Calendar + Google Sheets

## 1. Architecture

```
 Patient on website
      │  clicks 🎙️
      ▼
┌──────────────────────┐   WebRTC audio   ┌───────────────────────────────┐
│ voice-widget.html    │ ◄──────────────► │ Vapi Assistant "Ayesha"       │
│ (@vapi-ai/web SDK)   │                  │  STT (ur-PK) → GPT-4o → TTS   │
└──────────────────────┘                  │  System prompt + 2 tools      │
                                          └──────────────┬────────────────┘
                              tool call (POST JSON)      │   ▲  {"results":[{toolCallId,result}]}
                                                         ▼   │
┌──────────────────────────────────────────────────────────────────────────────────────┐
│ n8n: Webhook → Parse Tool Call → Validate (hours/Sunday/past) → Is Valid?            │
│        ├─ no ─────────────────────────────────────────────────────► Respond to Vapi  │
│        └─ yes → Google Calendar: Get Day Events → Compute Free Slots → Book Now?      │
│                   ├─ no (check only / slot taken) ──────────────────► Respond to Vapi │
│                   └─ yes → Create Event → Log to Sheets → Booking Confirmed → Respond │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

**Why the design looks like this:**
- **Vapi handles the conversation.** Its LLM asks the questions and decides when to call tools. n8n is a fast, deterministic tool backend. This keeps latency low, because there's no second LLM inside n8n.
- **Two tools:** `check_availability` lets the agent confirm a slot before booking. `book_appointment` checks for conflicts again right before it creates the event, so two callers can't book the same slot.
- **The code decides availability, not the AI.** The clinic rules (Mon–Sat, 4–9 PM, 20-minute slots, no past times) live in the `Validate Request` node, so the LLM can't make up a free slot.

## 2. Prerequisites
| Need | Notes |
|---|---|
| n8n (Cloud or self-hosted) | Must be reachable over public **HTTPS**. Vapi can't call `localhost`; for local testing, use ngrok or Cloudflare Tunnel. |
| Google account for the doctor's calendar | Use a dedicated calendar, e.g. "Clinic Appointments". |
| Google Sheet | Tab named `Appointments`, with the header row in step 3.4. |
| Vapi account | vapi.ai. Gives you a public key + private key. |

## 3. n8n setup

### 3.1 Import
n8n → **Workflows → Import from File** → `n8n-clinic-workflow.json`.

### 3.2 Credentials
1. **Google Calendar OAuth2:** open `Get Day Events` → Credential → *Create new*. On n8n Cloud, click *Sign in with Google*. If you self-host, create an OAuth client in Google Cloud Console, enable the Calendar API, and add the n8n redirect URL.
2. In **both** `Get Day Events` and `Create Appointment`, pick your clinic calendar from the **Calendar** dropdown. It's set to `primary` by default.
3. **Google Sheets OAuth2:** open `Log to Google Sheets` → set the credential → replace `PASTE_YOUR_SHEET_ID` with the ID from your sheet URL (`docs.google.com/spreadsheets/d/<THIS_PART>/edit`).

> After import, open each Google node once and check that the **After / Before** (timeMin/timeMax) fields still show `{{ $json.dayStart }}` / `{{ $json.dayEnd }}`. Newer n8n versions sometimes move these fields between "Options" and the main panel.

### 3.3 Secure the webhook
`Vapi Webhook` → Authentication → **Header Auth** → new credential:
- Name: `X-Clinic-Secret`
- Value: a long random string. Use the same value in `vapi-tools.json`.

### 3.4 Sheet header row (row 1 of the `Appointments` tab)
```
Booked At | Ref | Patient Name | Phone | Reason | Date | Time | Language | Calendar Event ID | Vapi Call ID
```

### 3.5 Node-by-node reference
| # | Node | Type | Key configuration |
|---|---|---|---|
| 1 | Vapi Webhook | Webhook v2 | POST, path `vapi-clinic`, **Respond: Using 'Respond to Webhook' node**, Header Auth |
| 2 | Parse Tool Call | Code | Reads `body.message.toolCallList[0]` → `toolCallId`, `tool`, `args` |
| 3 | Validate Request | Code | `CFG` block at the top holds clinic hours, slot length, and Sunday closure. Normalises `03xx…` → `+923xx…`, builds a PKT (+05:00) start/end, creates the ref code |
| 4 | Is Valid? | IF | `{{ $json.valid }}` is true |
| 5 | Get Day Events | Google Calendar → Event → Get Many | Return All ✔, After `{{dayStart}}`, Before `{{dayEnd}}`, Single Events ✔, **Settings → Always Output Data ✔** (otherwise an empty day stops the flow) |
| 6 | Compute Free Slots | Code (run once for all items) | Checks overlap with existing events, treats all-day events as blocked, returns the 3 nearest free 20-minute slots |
| 7 | Book Now? | IF | `tool === 'book_appointment' && isFree` |
| 8 | Create Appointment | Google Calendar → Event → Create | Start/End = `{{ $json.start }}` / `{{ $json.end }}`, summary `🩺 Name (CL-xxxxx)`, description with phone + reason |
| 9 | Log to Google Sheets | Google Sheets → Append Row | **On Error: Continue**, so a Sheets outage never blocks a confirmed booking |
| 10 | Booking Confirmed | Edit Fields (Set) | `reply = "BOOKED: … Reference code …"` |
| 11 | Respond to Vapi | Respond to Webhook | Respond With JSON: `{ "results": [ { "toolCallId": …, "result": $json.reply } ] }` |

### 3.6 Activate
Toggle the workflow **Active**. Copy the **Production URL**: `https://YOUR-N8N-DOMAIN/webhook/vapi-clinic`.

### 3.7 Test without voice (curl)
Change the date to an upcoming Mon–Sat:
```bash
curl -X POST https://YOUR-N8N-DOMAIN/webhook/vapi-clinic \
  -H "Content-Type: application/json" -H "X-Clinic-Secret: YOUR_SECRET" \
  -d '{"message":{"type":"tool-calls","call":{"id":"test"},
       "toolCallList":[{"id":"tc_1","type":"function","function":{
         "name":"book_appointment",
         "arguments":{"patient_name":"Ali Khan","phone":"03001234567","reason":"fever 3 days",
                      "date":"2026-11-24","time":"18:00","language":"ur"}}}]}}'
```
Expected response:
```json
{"results":[{"toolCallId":"tc_1","result":"BOOKED: Appointment confirmed for Ali Khan on Tuesday, November 24 at 6:00 PM. Reference code CL-12345. ..."}]}
```
Run the same request again: you should now get `NOT_BOOKED … Nearest free times …`. That shows the double-booking check works.

**Possible replies the agent will receive:**
- `AVAILABLE`
- `NOT_AVAILABLE`, with the nearest free times
- `BOOKED`, with a reference code
- `NOT_BOOKED`, with alternatives
- `CLOSED` (Sunday or outside 4–9 PM)
- `INVALID` (bad format, past time, missing name or phone)

## 4. Vapi setup
1. **Create the tools:** Dashboard → **Tools → Create Tool → Function**. Create both tools from `vapi-tools.json`: name, description, parameters, server URL, the `X-Clinic-Secret` header, and the spoken "Ek second, main check karti hoon" messages.
2. **Create the assistant:** Dashboard → **Assistants → Create → Blank**:
   - **Model:** OpenAI `gpt-4o`, temperature 0.4. Paste `system-prompt.md` into the System Prompt and fill in the [BRACKETS].
   - **First message:** the Urdu greeting from `assistant_settings_reference` in `vapi-tools.json`.
   - **Transcriber:** Azure, `ur-PK`.
   - **Voice:** Azure `ur-PK-UzmaNeural` (female) or `ur-PK-AsadNeural` (male).
   - **Tools:** attach `check_availability` and `book_appointment`.
   - **Advanced:** enable background denoising. Silence timeout 30s, max duration 10 min.
3. **Talk to Assistant** (dashboard button) to test before you embed it.
4. Copy the **Assistant ID** and your **Public Key**. Never put the private key in a website.

**Urdu/English tuning — this is the part to test most:**
- Urdu TTS needs Urdu script. The prompt tells the LLM to write Urdu in اردو script with English words kept in English. Azure's Urdu voices read mixed text reasonably well.
- If English-speaking patients aren't transcribed well with `ur-PK`, try a multilingual / code-switching transcriber (Gladia, or Deepgram multilingual). Compare 5–10 real test calls before you pick one.
- Provider options and model names change often, so check what Vapi currently lists in its dropdowns.

## 5. Website widget
1. Open `voice-widget.html` and set `VAPI_PUBLIC_KEY` and `ASSISTANT_ID`.
2. Test locally: `npx serve .` → open `http://localhost:3000/voice-widget.html` (the mic works on localhost).
3. To embed on your site, copy the widget `<style>` rules (from `#cv-root` down), the `<div id="cv-root">` block, and the `<script type="module">` block into your pages. On WordPress, use a "Custom HTML" block or a header/footer code plugin.
4. Change `--cv-brand` / `--cv-brand-2` to match your clinic's colours.

Your site must use HTTPS, or browsers will block the microphone.

## 6. Go-live checklist
- [ ] 10+ test calls covering Urdu-only, English-only, mixed, interruptions, "kal shaam 6 baje", a Sunday request, a slot that's taken, and an emergency phrase.
- [ ] The doctor blocks leave or holidays as events in the clinic calendar. The agent treats them as busy, and all-day events block the whole day.
- [ ] In Vapi, decide on call recording and add a consent line to the first message if you keep recordings.
- [ ] Add a site disclaimer: "AI receptionist, bookings only, not medical advice."
- [ ] Set n8n → Settings → Error Workflow to notify the clinic (WhatsApp/email) when the booking flow fails.
- [ ] Watch Vapi → Call Logs for the first week and tighten the prompt based on real calls.

## 7. Next upgrades
1. **WhatsApp confirmation:** after `Log to Google Sheets`, add a WhatsApp Business Cloud node (or Twilio) that sends this template:
   > ✅ *Appointment Confirmed*
   > Assalam o Alaikum {{name}}! Aap ka appointment Dr. [Name] ke saath *{{day}}, {{time}}* ko confirm hai.
   > 📍 [Clinic address] · Ref: {{refCode}}
   > Barah-e-karam 10 minute pehle tashreef layein. Reschedule ke liye is message ka jawab dein.
2. **Reminder 3 hours before:** a Schedule Trigger every 30 minutes → Calendar "Get Many" for the next 3 hours → WhatsApp reminder.
3. **Reschedule/cancel tool:** look up the appointment by phone + ref in Sheets → update or delete the Calendar event.
4. **Phone line:** attach the same assistant to a Vapi phone number so walk-in callers get the same receptionist.
