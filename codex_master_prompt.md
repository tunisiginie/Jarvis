# Personal Jarvis — Codex Build Prompt (ChatGPT Agent)

Use this prompt in **Codex** to scaffold and build a production-shaped Personal Jarvis app.  
**Agent requirement:** Use **ChatGPT** as the coding agent (not a custom agent persona).

---

## Prompt to paste into Codex

```text
Build a production-ready, installable, voice-first personal assistant web app called Personal Jarvis.

You are ChatGPT acting as the Codex coding agent. Do not ask me to create a custom “master blueprint” prompt; treat this message as the source of truth and execute it directly.

Execution mode
1) Inspect workspace first and create/update:
   - AGENTS.md
   - README.md
   - docs/architecture.md
   - docs/setup.md
   - docs/security.md
2) Build in small verifiable steps:
   - scaffold app + dependencies
   - Firebase config + emulator setup
   - UI shell (mobile-first + desktop)
   - auth (anonymous, Google, email-link, account linking)
   - chat + push-to-talk voice
   - memory system
   - deep research jobs
   - email drafts + optional Gmail draft push
   - image generation/editing
   - browser automation worker
   - rules, indexes, tests
   - deployment config
3) Run lint, typecheck, tests, and production build before completion.
4) If any service is unavailable, implement abstraction + fallback and document clearly.

Product goals
- Installable PWA for phone + desktop
- Text + voice conversation
- Push-to-talk always available
- Wake-term only as progressive enhancement with capability detection
- Factual/current answers must include citations when required
- Never claim actions completed when they were not
- Background deep research workflow with job statuses + notifications
- Image generation/editing
- Email draft generation and optional Gmail draft creation after OAuth consent
- Server-side browser automation task system
- Plans/tasks/reminders
- CSV/PDF/image file analysis and transformation flows
- Durable user-controlled memory with review/export/delete

Stack decisions
- Next.js App Router + TypeScript strict
- Tailwind + shadcn/ui + Lucide
- Firebase App Hosting, Auth, Firestore, Storage, App Check, Remote Config, FCM, Emulator Suite
- Cloud Tasks for async jobs
- Cloud Run worker for browser automation / heavy research
- Gemini Live API for realtime voice with server-minted ephemeral session token endpoint
- Server-side AI flows for non-live features
- Model IDs and tier budgets configurable via Remote Config (not hardcoded)

Data model (user-scoped)
/users/{userId}
/users/{userId}/threads/{threadId}
/users/{userId}/threads/{threadId}/messages/{messageId}
/users/{userId}/memories/{memoryId}
/users/{userId}/tasks/{taskId}
/users/{userId}/plans/{planId}
/users/{userId}/researchJobs/{jobId}
/users/{userId}/browserTasks/{taskId}
/users/{userId}/emailDrafts/{draftId}
/users/{userId}/files/{fileId}
/users/{userId}/generatedImages/{imageId}
/users/{userId}/notifications/{notificationId}
/users/{userId}/devices/{deviceId}
/users/{userId}/settings/app

Security requirements
- Strict per-user isolation in Firestore rules
- request.auth.uid must equal path userId
- Leaf docs must contain matching userId
- Storage locked to /users/{userId}/...
- Validate MIME + size constraints
- Keep secrets server-side only
- Verify App Check on custom endpoints where meaningful

Operational honesty requirements
- Never fabricate citations
- Never mark tool/browser/email actions successful without proof/API success
- Surface failed/incomplete actions clearly

Required files
- firestore.rules
- storage.rules
- firestore indexes config
- apphosting.yaml
- .env.example
- worker Dockerfile/config
- scripts for emulators/tests

Testing
- Unit tests for schemas/core utils
- Rules tests with Firebase Emulator Suite
- Integration tests for auth upgrade + critical flows
- E2E tests for: anonymous entry, account upgrade, text chat, deep research status, memory CRUD, file upload, Gmail draft mock path
- Browser worker test (real or mocked)

Final output format
1) concise architecture summary
2) important file tree
3) exact env vars
4) local setup commands
5) deploy steps
6) implemented features list
7) intentionally deferred items with reasons

Non-negotiables
- No TODO placeholders in shipped flows
- Secure-by-default backend
- Progressive enhancement for browser-dependent features
- User-controlled privacy lifecycle (export/delete/forget/wipe)
```

---

## Notes

- This version is rewritten for **Codex execution** and explicitly pins **ChatGPT as the agent**.
- It keeps your original architecture intent while removing the need for you to craft a separate custom meta-prompt.
