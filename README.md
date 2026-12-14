# Due Soon

A small coursework deadline tracker for students. It gives one student a clear place to add assignments, see what is due next, and mark finished work complete.

## Problem and scope

- **Problem:** Students need one simple place to track upcoming coursework deadlines.
- **Persona:** A student managing deadlines across their courses.
- **Core journey:** Open the dashboard, add a deadline, find it in the upcoming list after refresh, and mark it complete.
- **Must-haves:** Mobile-friendly dashboard, add and complete actions, empty/loading/storage-error states, save confirmation, refresh persistence.
- **Non-goals:** Accounts, shared records, reminders, grade analytics, campus-system integrations.
- **Persistence:** Browser `localStorage`, under `vibeshift-deadlines-v1`. Records stay in the same browser profile and device; this prototype has no shared server database.
- **Team ownership:** Student interviews are complete and documented below; the student team owns the validation summary and demo narration. The developer owns implementation and the technical walkthrough. Split UI review across teammates if available.

Sample items use generic course names and dates relative to the day the page is first opened. They are demonstration data, not institutional information. The sample list is installed only when no saved list exists; users can complete them and add their own deadlines.

## Data flow

`app/page.tsx` is a client component because it reads browser storage. On mount it loads and validates the saved JSON, or creates sample records for a first visit. Form actions update React state; a state effect writes the updated list back to local storage. Upcoming and completed lists are derived from that state. No credentials, API keys, or external database are used.

## Run locally

Requires Node.js 20.9 or newer and npm.

```bash
npm install
npm run dev
```

Open `http://localhost:3000`. To create a production build, run `npm run build` and then `npm start`.

## Deploy publicly

1. Push this repository to a Git host.
2. Import it into Vercel (or another Next.js host) and deploy with the default build command, `npm run build`.
3. Share the public URL. Since storage is browser-local, each judge starts with the sample list in their own browser and their edits persist there across refreshes.

No environment variables are needed for this prototype. If a shared database is added later, keep credentials in the hosting provider's environment settings and out of Git.

## Student interviews

### Interview responses

Three students described different ways of tracking coursework and reported pressure or negative experiences:

- **Student 1:** Current method: “In my diary.” Difficulty: “A lot of study pressure and exams.” Experience: “Yes, teacher scolded me.”
- **Student 2:** Current method: “In my phone's notepad.” Difficulty: “Study pressure.” Experience: “Yes, a lot of times and it led to my study loss.”
- **Student 3:** Current method: “In my calendar.” Difficulty: “Exam pressure.” Experience: “Yes, I lost my marks.”

These are three interview responses; they do not establish how common the problem is across the institution. The tracker addresses the specific request for one place to list deadlines, while the interviewees’ comments about pressure and outcomes are recorded here without attributing those outcomes to any particular tracking method.

## Three-minute demo

1. **0:00–0:35 — Problem:** “We interviewed three students. One tracks work in a diary, one in a phone notepad, and one in a calendar. They described study or exam pressure; their experiences included a teacher scolding one student, another saying it led to their ‘study loss,’ and another saying they lost marks. These interviews are a small validation check, not a claim about all students. We built a single deadline list to make coursework due dates easier to see.”
2. **0:35–1:25 — Core journey:** Show the dashboard and sample upcoming tasks. Add a real demo item with a course and due date. Point out the save confirmation and that it appears in the list.
3. **1:25–1:50 — Completion:** Mark an item complete, show it leave Upcoming and appear under Done. Toggle it back if helpful.
4. **1:50–2:15 — Persistence:** Refresh and show that the added item and its status remain.
5. **2:15–3:00 — Architecture:** Explain that Next.js serves the page; the deadline form updates React state; one effect writes the list to `localStorage`; the first visit gets generic sample records. There is no login or shared backend, so data belongs to that browser.

### Likely technical questions

- **Where is data stored?** In browser local storage, keyed by `vibeshift-deadlines-v1`; it survives refreshes in the same browser profile.
- **Can another student see my list?** No. This version is personal and device-local. Shared lists would need a backend and identity model, which are out of scope.
- **Why no account?** A judge can try the full journey immediately. Local storage keeps the prototype small and avoids collecting student data.
- **What happens if storage fails?** The screen shows a warning and continues with in-memory state for the current page session.
- **What is the next validation step?** These three interviews are an initial check, not evidence of institution-wide prevalence. Gather more student feedback before expanding the product. If a shared list is later justified, add a hosted database and authentication; keep secrets in deployment environment variables.

