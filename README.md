# 🎙️ AI Voice Sales Agent — AI_CALL

An AI-powered voice agent that makes and receives real phone calls to act as a virtual sales counselor for a coding bootcamp. It talks to callers, answers course-related questions, handles objections, walks them through course selection, and books demo classes — all over a live phone call, powered by **Flask** and **Twilio**.

> Built during a hands-on workshop on building voice-based AI agents.

## 📞 What It Does

When someone calls the Twilio number (or the agent calls them), they're greeted by an AI sales counselor that can:

- Introduce the course and gauge interest (yes/no)
- Answer questions about **fees, placements, curriculum, batch timings, demo classes,** and more
- Handle common objections (e.g. "it's too expensive", "I don't have time")
- Guide the caller through **course selection**
- Book a **free demo class** by collecting preferred day and time
- Collect the student's **name and mobile number** to confirm the booking
- Save confirmed bookings to `student_bookings.json`
- Respond in a natural, mixed **English–Telugu conversational style** using Twilio's `Polly.Aditi` voice

## 🏗️ How It Works

1. **Twilio** receives the phone call and forwards it to a Flask webhook (`/voice`).
2. Flask replies with **TwiML** that greets the caller and uses Twilio's `<Gather>` to capture their speech.
3. Twilio transcribes the caller's speech and POSTs the text to `/process`.
4. The app runs the transcript through a **rule-based conversational engine**:
   - Detects intent (yes/no, question type, objection, course/day/time selection) using keyword and pattern matching
   - Pulls answers from a structured **knowledge base** (`knowledge_base.py`)
   - Tracks conversation **stage** and **state** per call (`CallSid`) so the agent knows what to ask next
5. Flask returns new TwiML with the agent's spoken reply and asks the next question — this loop continues until the call ends or a booking is confirmed.
6. Confirmed demo bookings are persisted to `student_bookings.json` via `booking_system.py`.

**Note:** `google-generativeai` is included in `requirements.txt` for LLM-based response generation; the current flow is driven by a rule-based intent/knowledge-base engine, with Gemini integration set up as the next step for more open-ended conversations.

## 🧩 Project Structure

```
AI_CALL/
├── app.py                  # Flask app — webhook endpoints, call state machine, dashboard
├── call.py                 # CLI script to trigger an outbound call via Twilio
├── knowledge_base.py       # Course info, fees, placements, FAQs — the agent's "knowledge"
├── question_answerer.py    # Detects question type & generates answers from the knowledge base
├── sales_intelligence.py   # Sales scripting: intros, objection handling, follow-ups
├── course_booking.py       # Course selection + demo day/time extraction and confirmation flow
├── booking_system.py       # Saves confirmed bookings to student_bookings.json
├── student_bookings.json   # Stores demo booking records
├── templates/               # Dashboard HTML (Flask render_template)
├── static/                  # Dashboard static assets (CSS/JS)
├── requirements.txt         # Project dependencies
└── .env.example              # Environment variable template
```

## ⚙️ Tech Stack

| Tool | Purpose |
|---|---|
| **Flask** | Web server hosting the Twilio webhooks and a simple dashboard |
| **Twilio Voice API** | Places/receives phone calls, captures speech, plays responses |
| **python-dotenv** | Loads API keys/config from a `.env` file |
| **google-generativeai** | Included for Gemini-based LLM response generation |
| **ngrok** | Exposes the local Flask server to the internet so Twilio can reach it |

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/surya21k/AI_CALL.git
cd AI_CALL
```

### 2. Create a virtual environment & install dependencies
```bash
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate   # macOS/Linux

pip install -r requirements.txt
```

### 3. Set up environment variables
Create a `.env` file in the project root (**never commit this file**) with:
```env
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_FROM_NUMBER=your_twilio_phone_number
VOICE_WEBHOOK_URL=https://<your-ngrok-subdomain>.ngrok-free.app/voice
STUDENT_PHONE_NUMBER=+91XXXXXXXXXX   # optional default for call.py
GOOGLE_API_KEY=your_gemini_api_key   # for future Gemini integration
SIMULATE_MODE=false                  # set true to test without placing a real call
```

### 4. Run the Flask server
```bash
python app.py
```

### 5. Expose it to the internet with ngrok
```bash
ngrok http 5000
```
Copy the generated HTTPS URL and set it as `VOICE_WEBHOOK_URL` (pointing to `/voice`) — both in your `.env` and in your Twilio phone number's **Voice webhook** settings.

### 6. Make a call
- **Inbound:** Call your Twilio number directly.
- **Outbound:** Trigger a call programmatically:
  ```bash
  python call.py +91XXXXXXXXXX
  ```
  Or without arguments, it will prompt you for a number.

## 🔐 Security Note

This project uses sensitive credentials (Twilio Auth Token, Gemini API key). Keep them in a local `.env` file that is **excluded via `.gitignore`** — never commit real keys to the repository. If a `.env` with live keys is ever pushed by mistake, rotate those keys immediately.

## 🛣️ Roadmap

- [ ] Wire up `google-generativeai` for dynamic, open-ended Q&A beyond the current rule-based engine
- [ ] Multi-language speech support beyond English/Telugu
- [ ] Admin dashboard to view/manage bookings
- [ ] Call analytics (conversion rate, drop-off stage, common objections)

## 📄 License

Add a license of your choice (MIT recommended for open-source portfolio projects).

---

Built as part of a hands-on AI voice agent workshop.
