# White Collar Realty — AI Voice Calling Agent
### Research, Architecture & Prototype Proposal
**Prepared by:** Dhruv Singh

---

## Part 1 — Research

### 1. What is an AI Voice Calling Agent?

An AI Voice Calling Agent is a software system that can make or receive phone calls and hold a real, spoken conversation with a person — without a human on the other end. It listens to what the caller says, converts that speech to text, uses a language model (like GPT-4o, Claude, or Gemini) to understand intent and decide a response, converts that response back into natural-sounding speech, and speaks it back — all in real time, with pauses and turn-taking that feel close to a human conversation.

Think of it as three specialists chained together for every second of a call:
- **Ears (Speech-to-Text / STT):** transcribes what the caller is saying.
- **Brain (LLM):** understands what the caller wants and decides what to say next.
- **Voice (Text-to-Speech / TTS):** speaks the reply back naturally.

A fourth piece, the **telephony layer** (like Twilio), is what actually connects this system to a real phone number so it can dial out or pick up calls.

### 2. How can it help White Collar Realty?

From a business lens, real estate has a specific pain point: leads come in fast (Meta/Google Ads, portals, WhatsApp) but a human sales consultant can't call everyone within minutes — and speed-to-lead is one of the strongest predictors of conversion in real estate. An AI voice agent solves the *first-touch* problem:

- **Lead qualification** — auto-call every new lead within seconds, ask budget, location preference, timeline, purpose (investment vs. end-use), and score them before a human ever gets involved.
- **Appointment / site-visit booking** — directly book a slot on the sales consultant's calendar during the call.
- **Missed-lead recovery** — call back leads who filled a form but never picked up a follow-up call (a huge leak in most CRMs).
- **Follow-up calls** — automated nurture calls at day 3, day 7, day 14 for leads who haven't converted yet.
- **Feedback collection** — post site-visit calls asking what the customer liked/disliked.
- **Property recommendation (secondary)** — based on qualification answers, suggest 2–3 matching projects before handoff to a human.
- **After-hours coverage** — a lead landing at 11 PM still gets an immediate call instead of waiting till 10 AM next day.

The core value isn't replacing the sales team — it's making sure **no lead goes cold before a human even engages**, and that the human consultant only spends time on leads that are already pre-qualified.

### 3. Existing Platforms

| Platform | Purpose | Advantages | Limitations | Real-world Cost/min (2026)* | Recommendation |
|---|---|---|---|---|---|
| **Bland AI** | All-in-one voice agent platform (STT+LLM+TTS+telephony bundled) | One bill, no juggling multiple vendors, fastest to launch | Less control over individual components, smaller ecosystem than Vapi | ~$0.09–$0.14/min all-inclusive | **Best for MVP** — lowest setup effort |
| **Vapi** | Developer-first orchestration layer; you plug in your own STT/LLM/TTS/telephony | Maximum flexibility, works with Claude/GPT/Gemini, huge provider choice, sub-500ms latency | "Bring your own stack" means managing 4+ vendor accounts/bills; advertised $0.05/min is *only* the platform fee — real cost lands at $0.13–$0.30/min once LLM+STT+TTS+Twilio are added | ~$0.13–$0.30/min (all-in) | **Best for Production** if we want full control |
| **Retell AI** | Similar to Vapi but more low-code, BYOK model | Faster to set up than Vapi, good dashboard/testing tools | Still BYOK — pay LLM/telephony separately; base fee $0.07/min | ~$0.11–$0.25/min (all-in) | Solid alternative to Vapi |
| **ElevenLabs (Conversational AI)** | Best-in-class TTS, now offers full conversational agents | Most natural-sounding voice on the market — important for real estate's brand trust | Conversational AI billed separately from TTS credits (~$5.50/hour of call time on top of subscription); pricier at scale | ~$0.10–$0.50/min depending on plan | Use **ElevenLabs specifically for the voice/TTS layer**, not necessarily the full stack |
| **Twilio** | Telephony/carrier layer only (the actual phone line) | Industry standard, integrates with everything, reliable | Not a voice-AI platform by itself — just the "phone wire" | Pay-per-minute carrier rates (~$0.01–$0.02/min) | Required as the underlying phone number provider regardless of stack chosen |
| **OpenAI / Gemini / Claude** | The "brain" (LLM) that powers the conversation logic | High reasoning quality, tool-calling for CRM lookups | Not voice-native by themselves — need pairing with STT/TTS | ~$0.01–$0.04/min of LLM inference | Claude/GPT-4o as the reasoning layer, called via Vapi/Retell |
| **n8n** | Workflow automation — connects the voice agent's outputs to CRM, Sheets, WhatsApp, Slack notifications | Free/self-hostable, visual builder, huge integration library | Not a voice platform — it's the "glue," not the "mouth" | Free (self-hosted) or ~$20+/mo (cloud) | Use for CRM sync + sales team notifications |

*All-in cost includes STT+LLM+TTS+telephony stacked together, not just the advertised platform-only rate — this is the number that actually matters for budgeting.*

**My honest read:** the advertised "$0.05/min" headline rates on these platforms are marketing — the real cost after stacking every component together is almost always $0.10–$0.30/min. Any architecture proposal needs to budget against the *real* number, not the headline one.

---

## Part 2 — Solution Design

### Customer Journey

```
Lead comes in (Website / Ads / WhatsApp / Portal / Landing Page)
        │
        ▼
Lead lands in CRM (or is captured via webhook) ──► within 60 seconds:
        │
        ▼
AI Voice Agent auto-dials the lead
        │
        ▼
Conversational flow (see below) — qualifies + books
        │
        ├── Hot lead (budget + intent matched) ──► Instant Slack/WhatsApp alert to
        │                                          sales consultant + calendar slot booked
        │
        ├── Warm lead (interested, not ready) ───► Added to nurture sequence
        │                                          (Day 3 / 7 / 14 follow-up calls)
        │
        └── Cold / not interested ───────────────► Logged, closed, no further calls
```

### AI Conversation Flow (sample script logic)

1. **Opening:** Identify itself as White Collar Realty's assistant, confirm the lead's name and the property/project they enquired about.
2. **Qualification questions:** Budget range → Preferred location/project → Purpose (self-use vs investment) → Timeline (ready to buy in 1 month / 3 months / just exploring).
3. **Branch logic:**
   - If budget + timeline match an active project → offer a site visit slot.
   - If not ready yet → ask permission for a follow-up call in X days, log preference.
4. **Booking:** If the lead agrees to a site visit, the agent checks the consultant's calendar (via API) and books directly, then sends an SMS/WhatsApp confirmation.
5. **Closing:** Summarize what was agreed, thank the caller, end call.
6. **Post-call automation:** Full transcript + qualification score + booking status pushed to CRM; consultant notified only for hot/warm leads (not every single call — this avoids alert fatigue for the sales team).

### Data Collection
Every call logs: caller intent, budget band, location preference, timeline, sentiment (interested/neutral/negative), call transcript, and recording — all tied to the lead's CRM record.

### CRM Integration
Voice agent platform → webhook → n8n workflow → CRM (e.g., Zoho/Salesforce/custom) update: creates/updates lead record, adds qualification tag, attaches transcript.

### Sales Team Notification
n8n triggers a WhatsApp/Slack message to the assigned consultant *only* when a lead is qualified as hot/warm, with a one-line summary + call recording link — not a raw dump of every call.

### Follow-up Automation
n8n schedules the next call attempt automatically based on the lead's stated preference (Day 3/7/14), and stops the sequence the moment a human consultant marks the lead as "in active conversation."

---

## Part 3 — Technical Architecture

### Recommended Stack

| Layer | MVP Choice | Production Choice | Why |
|---|---|---|---|
| **LLM (brain)** | Claude 3.5/GPT-4o-mini | Claude Sonnet / GPT-4o | Needs strong reasoning for branching qualification logic + tool-calling to check calendars |
| **Voice platform (orchestration)** | Bland AI (all-inclusive) | Vapi or Retell (full control) | Bland = fastest MVP with one bill; Vapi/Retell = better long-term flexibility and cost optimization at scale |
| **TTS (voice quality)** | Platform's default voice | ElevenLabs (branded, natural voice) | Real estate = trust-heavy category; a natural voice matters for brand perception |
| **STT** | Deepgram (bundled via platform) | Deepgram Nova-3 | Fast, accurate, cheap (~$0.008/min) |
| **Telephony** | Twilio | Twilio | Industry standard, works with every platform above |
| **Automation / glue** | n8n (self-hosted, free) | n8n (cloud) | Connects call outputs to CRM/WhatsApp/Slack without custom backend code |
| **Database** | Supabase (free tier, Postgres) | Supabase / dedicated Postgres | Free tier is generous, has built-in auth + realtime, easy for a small team to manage |
| **Hosting** | Vercel/Netlify (free tier) for any dashboard | Vercel + dedicated backend | Free, fast, zero-DevOps for a small internal tool |
| **CRM** | Google Sheets (genuinely, for MVP) or free-tier Zoho | Existing CRM via API/webhook | Don't build a CRM — integrate with whatever White Collar Realty already uses |

### Required APIs
- Voice platform API (Vapi/Bland/Retell)
- LLM API (Anthropic/OpenAI)
- Twilio API (calling)
- Calendar API (Google Calendar, for site-visit booking)
- CRM API/webhook (lead sync)
- WhatsApp Business API or Slack API (notifications)

### Free vs Paid Breakdown
**Free/cheap to start:** n8n (self-hosted), Supabase free tier, Vercel/Netlify free tier, Bland/Vapi free trial credits (~$10–90k minutes on startup programs), Google Sheets as a stub CRM.
**Will cost money at real volume:** per-minute voice platform charges (~$0.10–$0.30/min all-in), LLM inference, ElevenLabs voice (if used), phone numbers (~$2/mo each).

**Realistic monthly cost estimate for MVP** (500 calls/month, ~3 min avg call): roughly ₹15,000–₹40,000/month (~$180–$480) all-in — far cheaper than one additional telecaller salary, which is the actual business comparison that matters here.

---

## Part 4 — Prototype

Given the scope, I've built a **conversation-flow + lead-dashboard mockup** that simulates what the sales team would actually see after the AI agent finishes a call — this demonstrates the qualification logic, scoring, and CRM-handoff concept without needing a live Twilio number for this round.

*(See attached interactive prototype — `voice_agent_dashboard.html`)*

It shows: an incoming lead → simulated AI conversation transcript → auto-generated qualification score → CRM sync status → consultant notification, i.e., the full Part-2 flow made visible.

---

## Part 5 — Product Thinking

### Biggest Technical Challenges
- **Latency:** Real conversations feel broken if there's more than ~800ms lag between the caller finishing a sentence and the AI responding. This means picking fast STT/TTS and keeping the LLM prompt lean.
- **Interruption handling:** Indian callers often talk over the agent or change their mind mid-sentence — the agent needs to detect and gracefully handle interruptions, not just wait for silence.
- **Hindi/Hinglish accents:** Most STT engines are tuned for clean English; real estate leads in India will speak Hinglish. This needs explicit testing and possibly a Hindi-tuned STT model.
- **Hallucination in qualification data:** the LLM must never *invent* a budget number or timeline the caller didn't actually say — this needs strict prompt constraints and confirmation loops ("just to confirm, your budget is around X, right?").

### Business Challenges
- Sales team trust: consultants may resist "an AI touching their leads first" — needs clear framing that AI does first-touch qualification, not replacing the sales conversation.
- Call abandonment: some leads may hang up on realizing it's an AI — needs a natural, upfront disclosure that still keeps them engaged.

### Privacy & Security Considerations
- Explicit consent/disclosure that the call is AI-assisted (also a regulatory expectation in many regions).
- Call recordings and transcripts contain PII (phone numbers, financial budget info) — must be stored encrypted, access-controlled, and only shared with the relevant consultant, not the whole team.
- Data retention policy — old call recordings for closed/dead leads should be purged periodically.

### Expected Implementation Timeline
- **Week 1–2:** MVP with Bland AI + Twilio + n8n + Google Sheets, testing on a small batch of real leads.
- **Week 3–4:** Refine conversation script based on real call outcomes, add ElevenLabs voice, connect real CRM.
- **Month 2+:** Move to Vapi/Retell for cost optimization at scale, add Hindi/Hinglish tuning, add outbound nurture sequences.

### Future Improvements (Post V1)
- Multilingual support (Hindi, regional languages) as a first-class feature, not an afterthought.
- Sentiment-based lead scoring using call tone, not just answers.
- Auto-generated property recommendations mid-call using a RAG pipeline over the project catalogue (an area I have direct hands-on experience in from a prior RAG-based project).
- A/B testing different conversation scripts to optimize for booking conversion rate.
- Integration with WhatsApp for a hybrid voice+text follow-up experience.

---

## Submission Notes

- Research document: this file (Markdown)
- Workflow diagram: included in Part 2
- Prototype: `voice_agent_dashboard.html` (attached)
- GitHub repo / live demo: to be added post-round if required
