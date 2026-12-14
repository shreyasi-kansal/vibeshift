# VibeShift Prompt Log

Keep this log factual. Add entries as prompts are used and update the review task with a specific observed issue before the final demo.

## Prompts used

1. **User prompt:** Asked for a 24-hour hackathon product: inspect first, propose three campus problem ideas, recommend one, lock scope before implementation, build a small polished Next.js/TypeScript app with persisted data and 375px usability, review it, and prepare a prompt log and demo script.
   - **Accepted:** The requested step-by-step workflow, tight scope, public deployability, mobile usability, persistence, and final review/demo materials.
   - **Adapted:** Proposed a personal coursework deadline tracker and recommended browser storage to keep the judge journey unblocked by accounts.
   - **Output accepted/changed:** The repository was empty, so I accepted a clean Next.js/TypeScript scaffold and generic sample records. I treated the proposed campus pain point as an assumption, not an institutional fact.
2. **User reply:** “lock deadline tracker”
   - **Accepted:** Locked the academic support and tracking problem, student persona, add → upcoming → complete journey, generic samples, and local persistence.

## Specific AI mistake and correction

- **Mistake found in code review:** The due-date field initially called `localDateOffset(1)` during render. Next.js can render that client component on the server in one timezone and hydrate it in a browser in another; near midnight, the server and browser could render different date values.
- **Correction:** Start the date field empty so server and first browser render agree, then set its default in the mount effect after the browser has loaded the sample records. Removed the similarly time-dependent `min` attribute. This was identified by code inspection; it has not been reproduced in a running browser because Node.js/npm are unavailable in the environment.
- **Second review issue:** The “due today or tomorrow” summary initially included overdue tasks because its predicate only checked `days <= 1`.
- **Correction:** Count only `0 <= days <= 1`. Also changed the status filters from tab roles without an associated tab panel to ordinary buttons with `aria-pressed` state.

## Validation record

- Student interviews completed; the exact responses are documented in the README. Student 1 tracks work “In my diary,” described “A lot of study pressure and exams,” and said “Yes, teacher scolded me.” Student 2 tracks work “In my phone's notepad,” described “Study pressure,” and said “Yes, a lot of times and it led to my study loss.” Student 3 tracks work “In my calendar,” described “Exam pressure,” and said “Yes, I lost my marks.” No broader prevalence claim is inferred from these three interviews.
- Implementation review: source review completed and the two issues above were corrected. A build and browser check remain pending because `node`, `npm`, and `npx` are not installed in the environment.
