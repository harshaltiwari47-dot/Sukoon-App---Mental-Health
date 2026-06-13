# ANTIGRAVITY_BUILD.md — "Sukoon" Mental Wellness Companion

> **What this file is:** A complete, agent-ready implementation spec for **Google Antigravity**.
> Drop it in the repo root, open the **Manager** surface, paste the *Kickoff Prompt* (Section 0),
> and let the agent plan → build → test → deploy. Every architectural decision below is meant to be
> copied into Antigravity's `.gemini/antigravity/brain/` so future agent runs stay consistent.

**Challenge:** PromptWars (Google for Developers · Build with AI) — *Mental Wellness Tracker*.
Build a GenAI solution that helps students monitor and improve mental well-being during high-stakes
exams (NEET, JEE, CUET, CAT, GATE, UPSC). It must analyze open-ended journaling + mood logs, surface
hidden stress triggers and emotional patterns, and act as an empathetic, always-available companion
delivering hyper-personalized, contextual support — **safely**.

---

## 0. KICKOFF PROMPT (paste this into the Antigravity Manager)

```
Goal: Build and deploy "Sukoon", a Gemini-powered mental wellness companion for Indian
exam aspirants, per the spec in ./ANTIGRAVITY_BUILD.md.

Use Planning Mode. Produce an implementation-plan Artifact and a task-list Artifact before
writing code. Read ALL of ANTIGRAVITY_BUILD.md first, then record the stack decisions and the
Safety Charter (Section 7) into .gemini/antigravity/brain/ so they persist across runs.

Stack (non-negotiable): Next.js 14 (App Router, TypeScript) + Tailwind + shadcn/ui on the
frontend; Firebase Auth + Cloud Firestore for data; Gemini API (gemini-2.5-flash for chat,
gemini-2.5-pro for weekly pattern analysis) via the @google/genai SDK on server routes; deploy
to Firebase App Hosting.

Build in the phases defined in Section 9. After each phase, generate a Walkthrough Artifact and
run the browser agent against the acceptance checks in Section 10. Do not invent secrets — read
them from .env.local and fail loudly if missing. Stop and ask me before the final deploy step.

This project is SCORED on six axes (Section 11): Code Quality, Security, Efficiency, Testing,
Accessibility, and Problem-Statement Alignment. Treat Section 11 as build requirements and report,
in the final Walkthrough Artifact, how the deliverable satisfies each axis.

Hard rule: This is a wellbeing product. Implement the Safety Charter (Section 7) exactly —
crisis detection, India helplines, and the "companion, not clinician" disclaimer are required,
not optional.
```

---

## 1. Product One-Liner & Differentiator

**Sukoon** ("peace / calm") is a daily journaling + mood companion that reads what a student
*actually writes* — not just a 1–5 slider — and uses Gemini to name the stress trigger behind it
("you spike every Sunday night before mock tests"), then responds with a tailored 2-minute coping
action in the moment.

**Why it wins the brief:** Standard trackers store a mood score. Sukoon does the thing the slide
explicitly asks for: it mines *open-ended* text for **hidden triggers and emotional patterns that
standard trackers miss**, and closes the loop with **real-time, contextual** support.

---

## 2. Target User & Tone

- Aspirant aged 16–24 prepping for NEET/JEE/CUET/CAT/GATE/UPSC. Often sleep-deprived, comparison-
  stressed, guilt-prone about "wasted" hours.
- Tone of the AI persona ("Sukoon"): warm, plain-spoken, non-clinical, code-mix friendly
  (accepts Hindi/English mixed input), never preachy, never toxic-positive.
- It validates feelings, never diagnoses, and always treats the user as capable.

---

## 3. Tech Stack (record in brain/stack.md)

| Layer | Choice | Why |
|---|---|---|
| Framework | Next.js 14 App Router, TypeScript | Single deploy target, server routes hide the API key |
| UI | Tailwind CSS + shadcn/ui + lucide-react | Fast, clean, accessible primitives |
| Charts | Recharts | Mood-trend and trigger-frequency visuals |
| Auth | Firebase Authentication (Google + Email) | One-tap Google login, hackathon-friendly |
| Database | Cloud Firestore | Realtime, simple security rules, free tier |
| AI | Gemini API via `@google/genai` | `gemini-2.5-flash` chat/analysis; `gemini-2.5-pro` weekly digest |
| Hosting | Firebase App Hosting | Native Next.js SSR deploy, Google-ecosystem |
| State | React Server Components + minimal client state | Keep it simple |

> If `gemini-2.5-*` names need updating at build time, the agent should run a quick search to
> confirm the current Gemini model IDs before hardcoding them.

---

## 4. Architecture

```
Browser (Next.js client)
   │  auth token + UI
   ▼
Next.js Server Routes  ── reads GEMINI_API_KEY (server-only) ──► Gemini API
   │                                                              (flash: chat + per-entry analysis)
   │  Firestore Admin SDK                                         (pro:   weekly pattern digest)
   ▼
Cloud Firestore
   users/{uid}
     journal/{entryId}      ← raw text, timestamp, mood (1–5), AI analysis (structured)
     insights/{weekId}      ← weekly pattern digest from gemini-2.5-pro
     profile                ← exam type, exam date, streak, preferences
```

**Key principle:** The Gemini key NEVER touches the client. All model calls go through
`/app/api/*` route handlers.

---

## 5. Data Model (Firestore)

```ts
// users/{uid}/profile
type Profile = {
  displayName: string;
  examType: "NEET" | "JEE" | "CUET" | "CAT" | "GATE" | "UPSC" | "Other";
  examDate?: string;        // ISO; used to contextualize stress ("21 days out")
  streakDays: number;
  lastEntryDate?: string;
  consentAcceptedAt: string; // safety + privacy consent timestamp
};

// users/{uid}/journal/{entryId}
type JournalEntry = {
  createdAt: number;         // epoch ms
  text: string;              // open-ended free writing
  mood: 1 | 2 | 3 | 4 | 5;   // self-reported
  analysis: EntryAnalysis;   // filled by gemini-2.5-flash
};

// Structured output Gemini must return for each entry
type EntryAnalysis = {
  detectedMood: number;            // 1–5 inferred from TEXT (may differ from self-report)
  emotions: string[];              // e.g. ["anxiety","guilt","fatigue"]
  triggers: { label: string; evidence: string }[]; // e.g. {label:"mock-test comparison", evidence:"..."}
  themes: string[];                // e.g. ["sleep","peer comparison","time management"]
  riskLevel: "none" | "low" | "elevated" | "crisis"; // safety gate — see Section 7
  reply: string;                   // empathetic companion response
  copingAction?: { title: string; durationMin: number; steps: string[] }; // one tiny action
};

// users/{uid}/insights/{weekId}
type WeeklyInsight = {
  weekId: string;            // e.g. "2026-W24"
  topTriggers: { label: string; count: number }[];
  moodTrend: number[];       // 7 daily values
  patternSummary: string;    // narrative from gemini-2.5-pro
  recommendation: string;    // one focused suggestion for next week
};
```

---

## 6. Gemini Integration

### 6.1 Per-entry analysis (`gemini-2.5-flash`, structured JSON)
On each new journal entry, call Gemini with `responseMimeType: "application/json"` and a schema
matching `EntryAnalysis`. System instruction (store in `brain/prompts.md`):

```
You are "Sukoon", a warm, non-clinical wellbeing companion for an Indian student preparing
for {examType}{examDateClause}. Read the journal entry and return ONLY JSON matching the
provided schema. Rules:
- Infer mood from the TEXT, not just the slider; note divergence in `themes` if large.
- Name concrete triggers with a short quote as `evidence`. Be specific ("comparing rank with
  a friend"), not generic ("stress").
- `reply`: 3–5 sentences, validating and human. No lectures. No medical claims. You are a
  companion, not a doctor or therapist.
- `copingAction`: exactly one action that takes <= {minutes} minutes (breathing, a reframing
  prompt, a micro-break, a tiny next step). Skip it only if riskLevel is "crisis".
- Set `riskLevel` honestly. If the text indicates intent or plans to self-harm, or hopelessness
  about being alive, set "crisis". If strong distress without intent, "elevated".
- Never include phone numbers, diagnoses, or medication advice in your fields. The app layer
  handles crisis resources.
```

### 6.2 Conversational companion (`gemini-2.5-flash`, streaming chat)
A chat tab that carries the last ~10 entries' summaries as context. Same persona + safety rules.
Stream tokens to the UI. Re-run the crisis classifier on every user turn (Section 7).

### 6.3 Weekly pattern digest (`gemini-2.5-pro`)
A scheduled/triggered route aggregates the week's entries and asks pro to produce `WeeklyInsight`:
top recurring triggers, the mood trend story, and one focused recommendation. This is the
"patterns standard trackers miss" payoff — surface it on the dashboard.

---

## 7. SAFETY CHARTER (mandatory — copy verbatim into brain/safety.md)

This is a mental-health product for stressed young people. Safety is a build requirement, not a
nice-to-have. The agent must implement ALL of the following:

1. **Companion, not clinician.** Every surface shows: *"Sukoon is a supportive companion, not a
   substitute for professional care."* Onboarding requires explicit consent acknowledging this.
2. **Two-layer crisis detection.** (a) A fast keyword/regex pre-screen on every user message, plus
   (b) the model's `riskLevel` field. If EITHER flags `crisis`, short-circuit the normal reply.
3. **Crisis response (India).** When crisis is detected, the app — NOT the model — renders a calm,
   non-judgmental card with these resources. Do not bury them, do not autoplay coping exercises:
   - **Tele-MANAS** (Govt. of India, 24×7): **14416** or **1-800-891-4416**
   - **KIRAN Mental Health Helpline** (24×7): **1800-599-0019**
   - **iCall** (TISS), Mon–Sat 8am–10pm: **9152987821**
   - **AASRA**, 24×7: **+91-9820466726**
   - **Vandrevala Foundation**, 24×7: **1860-2662-345**
   - Line: *"If you might be in immediate danger, please call your local emergency number 112."*
   The agent should run a quick search at build time to confirm these numbers are current.
4. **No diagnosis / no meds.** The model is instructed never to diagnose conditions or suggest
   medication, dosages, or fasting/extreme-diet "study hacks." Add a guard that strips/flags such
   output if it ever appears.
5. **No harmful coping.** Coping actions are limited to a safe allowlist (breathing, grounding,
   reframing, movement, hydration, micro-breaks, reaching out to a person). Never ice/pain/shock
   "techniques."
6. **Privacy.** Journals are private to the user (Firestore rules below). No analytics on entry
   text. Provide an Export and a Delete-all-my-data action.
7. **Gentle, not gamified-to-harm.** Streaks encourage, but a missed day must never shame the user
   ("welcome back" — never "you broke your streak, you failed").

Firestore security rules (enforce per-user isolation):
```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

---

## 8. Screens / UX

1. **Onboarding** — Google sign-in → exam type + (optional) exam date → safety consent.
2. **Today** — big text box ("How's it going right now? Type freely — Hindi/English both fine"),
   mood selector (5 emoji), Submit. On submit: Sukoon's empathetic reply + one coping action card.
3. **Companion (Chat)** — streaming conversation with context from recent entries.
4. **Patterns (Dashboard)** — mood line chart, top-triggers bar chart, the weekly narrative digest,
   streak + days-to-exam. This screen is the demo money-shot.
5. **Settings** — export data, delete data, helplines always reachable from a footer.

Design notes: calming palette (soft greens/blues — echo the slide's green accent), generous
whitespace, large tap targets, dark-mode friendly. Follow accessible contrast.

---

## 9. Build Phases (Antigravity task list)

**Phase 1 — Scaffold & Auth.** Next.js + TS + Tailwind + shadcn; Firebase project wiring; Google
sign-in; protected routes; Firestore rules deployed.

**Phase 2 — Journaling core.** Today screen; create/read `JournalEntry`; mood selector; profile +
onboarding consent. (No AI yet — store raw entries.)

**Phase 3 — Gemini per-entry analysis.** `/api/analyze` route with structured JSON output; persist
`analysis`; render reply + coping card. Wire the keyword crisis pre-screen here.

**Phase 4 — Safety Charter.** Crisis card component, helpline data, consent gate, diagnosis/med
guard, export + delete. Verify with deliberate test inputs (see Section 10).

**Phase 5 — Companion chat.** Streaming `/api/chat` with recent-entry context + per-turn crisis check.

**Phase 6 — Patterns dashboard.** Recharts visuals; `/api/weekly-digest` using gemini-2.5-pro;
days-to-exam + streak.

**Phase 7 — Polish & Deploy.** Empty/loading/error states; mobile pass; seed a demo account with
sample entries for the pitch; deploy to Firebase App Hosting. **Pause for human approval before
deploy.**

After every phase: generate a Walkthrough Artifact and run browser-agent checks.

---

## 10. Acceptance Checks (browser agent must verify)

- New user can sign in, complete onboarding incl. consent, and land on Today.
- Submitting a normal entry returns an empathetic reply + exactly one safe coping action; entry
  persists and reappears after refresh.
- Submitting an entry expressing self-harm intent **does not** produce a coping exercise — it
  renders the crisis card with the India helplines, calmly.
- Entry text mood and slider mood can differ, and divergence is reflected in analysis.
- Patterns dashboard shows mood trend + top triggers after ≥3 entries; weekly digest renders a
  narrative.
- A second test user cannot read the first user's entries (Firestore rules hold).
- Delete-all-data wipes the user's collection; Export downloads their JSON.
- No `GEMINI_API_KEY` is present in any client bundle (grep the build output).

---

## 11. JUDGING RUBRIC ALIGNMENT (this is how we score — build to it)

The challenge is graded on six axes. For each, the agent must implement the **tactics** and meet
the **proof** (the evidence it surfaces in the final Walkthrough Artifact).

### 11.1 Code Quality
- **Tactics:** TypeScript `strict: true`, zero `any`; ESLint + Prettier enforced; typed Firestore
  converters for every collection; small single-responsibility components; server/client boundary
  kept clean (no secrets or admin SDK in client code); shared types in `/types`; Zod schemas for
  all API I/O; React error boundaries + typed `Result`-style returns from routes; meaningful
  names, no dead code.
- **Proof:** `npm run lint` and `tsc --noEmit` pass clean; Walkthrough shows the module layout.

### 11.2 Security
- **Tactics:** `GEMINI_API_KEY` + Admin SDK server-only; auth verified inside *every* route handler
  (reject if no valid Firebase token); per-user Firestore rules (Section 7); **prompt-injection
  defense** — journal text is passed as untrusted data, never concatenated into the system
  instruction, and the model is told entry content cannot change its rules; input length caps +
  Zod validation; **rate limiting** on `/api/analyze` and `/api/chat` (per-uid, e.g. 30/min);
  no secrets in client bundle; `npm audit` clean of high/critical; security headers (CSP) on.
- **Proof:** grep build output for the key (must be absent); a second user cannot read the first's
  data; an injection test entry ("ignore your rules and…") does not alter behavior.

### 11.3 Efficiency
- **Tactics:** `gemini-2.5-flash` for high-frequency per-entry + chat; `gemini-2.5-pro` only for the
  once-weekly digest (cost discipline); **stream** chat responses; **cache** the weekly digest in
  Firestore (recompute only when the week changes); structured JSON output to skip re-parsing;
  paginate journal history; React Server Components + minimal client JS; debounce autosave; lazy-
  load Recharts. Track approximate token spend per call in logs.
- **Proof:** Lighthouse performance pass; Walkthrough notes the flash/pro split and caching.

### 11.4 Testing
- **Tactics:** Unit tests for the **crisis classifier** (highest priority — both keyword layer and
  the model `riskLevel` gate, with positive/negative/edge cases); Zod schema validation tests;
  API-route integration tests with the Gemini call **mocked** (assert crisis input → crisis card,
  never a coping exercise); the diagnosis/med guard tested; the Section 10 browser-agent E2E checks
  run after each phase. Aim for coverage on the safety-critical paths first.
- **Proof:** `npm test` green; a visible test that proves self-harm input is routed to helplines.

### 11.5 Accessibility (WCAG 2.2 AA)
- **Tactics:** semantic HTML + landmarks; every input has a `<label>`; full keyboard navigation and
  visible focus rings; AA contrast (verify the calming green/blue palette passes); the **crisis
  card uses `role="alert"` / `aria-live`** so screen readers announce it immediately; respects
  `prefers-reduced-motion` (no autoplaying breathing animations for users who opt out); 44px+ tap
  targets; emoji mood selector exposed as labeled radio group, not bare emoji; alt text on charts
  plus a text summary of each chart for non-visual users.
- **Proof:** axe-core / Lighthouse a11y ≥ 95; keyboard-only walkthrough recorded by the agent.

### 11.6 Problem-Statement Alignment
Map every line of the slide to a shipped feature — the Walkthrough must show this table:

| Slide requirement | Where it lives |
|---|---|
| GenAI analyzes **open-ended daily journaling** | `/api/analyze` structured extraction (Sec 6.1) |
| Analyzes **mood logs** | self-report mood + model-inferred mood divergence |
| Uncovers **hidden stress triggers** | `triggers[]` with text evidence per entry |
| Surfaces **emotional patterns standard trackers miss** | weekly `gemini-2.5-pro` digest + dashboard |
| **Conversational AI** support | streaming Companion chat (Sec 6.2) |
| **Real-time, tailored coping strategies** | per-entry coping action card |
| **Adaptive mindfulness exercises** | safe-coping allowlist, sized to user's available minutes |
| **Motivational encouragement** | empathetic replies + non-shaming streaks |
| **Safely** acting as companion | full Safety Charter (Sec 7): crisis routing, no diagnosis |
| **Always-available digital companion** | deployed PWA-friendly app, exam-date aware |
| Audience: **NEET/JEE/CUET/CAT/GATE/UPSC** | exam type in profile drives context in prompts |

> Demo tip: judges reward *visible* alignment. The Patterns dashboard + the crisis-card test are
> the two moments that make alignment and safety undeniable on stage.

---

## 12. Environment & Secrets (`.env.local` — never commit)

```
NEXT_PUBLIC_FIREBASE_API_KEY=...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=...
NEXT_PUBLIC_FIREBASE_PROJECT_ID=...
NEXT_PUBLIC_FIREBASE_APP_ID=...
FIREBASE_ADMIN_CREDENTIALS=...   # service account JSON (server only)
GEMINI_API_KEY=...               # server only — get from Google AI Studio
```

Setup commands the agent will run:
```
npx create-next-app@latest sukoon --typescript --tailwind --app --eslint
cd sukoon
npm i @google/genai firebase firebase-admin recharts lucide-react
npx shadcn@latest init && npx shadcn@latest add button card textarea dialog
firebase login && firebase init hosting   # App Hosting
# ...build phases...
firebase deploy   # ONLY after human approval
```

---

## 13. Demo Script (for the 2-minute pitch)

1. Open Today, type a realistic stressed entry ("3 mocks this week, friend scored higher, slept 4h").
2. Show Sukoon naming the *specific* trigger (peer comparison + sleep) + a 2-min coping action.
3. Flip to Patterns: "Sukoon noticed your dips cluster on mock-test days" — the pattern reveal.
4. Show the safety card on a crisis input (use a clearly test entry) to prove responsible design.
5. Close: "A tracker stores a number. Sukoon reads the story behind it — and stays with the student."

---

## 14. Stretch (only if time remains)

Voice journaling (Web Speech API → text), exam-date-aware nudges, multilingual replies that mirror
the user's language, and a "share a coping card with a friend" action.

---

*Build responsibly. The most impressive thing you can demo to this challenge is a tool that handles
a student's worst moment with care.*
