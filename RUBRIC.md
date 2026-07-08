# Smith Vetting Rubric v1.0

**Version:** 1.0  
**Last updated:** 2026-07-07  
**Status:** Active — this is the rubric used for all Smith applications

> This document is public by design. Clients can verify what "vetted Smith" means.  
> Applicants can prepare. Community can propose improvements via PR.

---

## How scoring works

Total: 100 points. Pass threshold: 70 points.  
No section may score below 50% of its maximum — a specialist who can't communicate is not a Smith.

| Section | Points |
|---------|--------|
| Technical Assessment | 60 |
| Reliability Signals | 25 |
| Communication | 15 |

---

## Section 1 — Technical Assessment (60 points)

### 1A. Auth (20 points)

**Test 1: Implement Supabase SSR auth from scratch (8 pts)**  
Given: a fresh Next.js App Router project with Supabase credentials.  
Task: wire up Google OAuth so sessions persist across page loads, server components read the session correctly, and the dashboard route is protected.  
Time limit: 90 minutes.

Pass criteria (all required):
- Uses `@supabase/ssr` createServerClient and createBrowserClient (not deprecated `auth-helpers`)
- Middleware refreshes session and returns the supabaseResponse object (not a new NextResponse)
- `app/auth/callback/route.ts` exists and calls `exchangeCodeForSession`
- Server components use `getUser()` not `getSession()`
- `/dashboard` redirects unauthenticated users to `/login`

Scoring:
- All 5 criteria met in < 90 min: 8 pts
- All 5 met in 90–120 min: 6 pts
- 4 of 5 met: 4 pts
- < 4 met: 0 pts

**Test 2: Identify auth anti-patterns in AI-generated code (6 pts)**  
Given: a Bolt.new-generated auth implementation with 6 planted issues.  
Task: review the code and list every issue you find.

The 6 planted issues (reviewers know these):
1. `getSession()` used in a server component instead of `getUser()`
2. Middleware returns `NextResponse.next()` instead of `supabaseResponse`
3. `auth/callback/route.ts` missing `exchangeCodeForSession`
4. `SUPABASE_SERVICE_ROLE_KEY` prefixed with `NEXT_PUBLIC_`
5. No `await` on `supabase.auth.getUser()` — session always null
6. `createClient` imported from `@supabase/supabase-js` in a server component (not `@supabase/ssr`)

Scoring:
- Finds 5–6 issues: 6 pts
- Finds 4 issues: 4 pts
- Finds 3 issues: 2 pts
- < 3 issues: 0 pts

Note: missing the middleware issue or the service role exposure are weighted more heavily in reviewer assessment.

**Test 3: Explain the fix clearly (4 pts)**  
Assessed qualitatively. Can the Smith explain *why* `getUser()` is safer than `getSession()` in server context? Can they articulate the cookie propagation issue in middleware?

- 4 pts = clear, technically accurate explanation a junior developer could follow
- 2 pts = mostly correct but vague or imprecise
- 0 pts = cannot explain the underlying mechanism

---

### 1B. Stripe & Payments (20 points)

**Test 1: Implement a Stripe webhook handler (10 pts)**  
Given: a Next.js API route skeleton and a Stripe test account.  
Task: implement a webhook handler that processes `checkout.session.completed` events.

Pass criteria (all required):
- Uses `request.text()` not `request.json()` for the raw body
- Calls `stripe.webhooks.constructEvent(body, sig, secret)` for signature verification
- Returns 400 on invalid signature, not 500
- Handles the event type check before processing
- Returns 200 immediately (does not await long-running operations inline)

Scoring:
- All 5 criteria met: 10 pts
- 4 of 5 met: 7 pts
- 3 of 5 met: 4 pts
- < 3 met: 0 pts

**Test 2: Diagnose a broken webhook (6 pts)**  
Given: a Stripe webhook handler that never fires in production (the most common Bolt.new pattern).  
Task: identify why.

The planted issues (reviewers know):
1. Uses `request.json()` instead of `request.text()` — signature always fails
2. Webhook secret is the signing secret from the dashboard, not the CLI `whsec_` key (a common confusion point)
3. No error logging — silently swallowing the constructEvent exception

Scoring:
- Identifies the `request.json()` issue: 4 pts (this is the critical one)
- Identifies all 3: 6 pts
- Misses `request.json()`: max 2 pts regardless of other findings

**Test 3: Explain idempotency (4 pts)**  
Stripe can send the same event multiple times. How do you handle it?

- 4 pts = describes checking `event.id` against a processed-events store before acting
- 2 pts = aware of the problem but solution is incomplete
- 0 pts = unaware

---

### 1C. Security (20 points)

**Test 1: Audit a sample AI-generated app for security issues (12 pts)**  
Given: a Next.js + Supabase app with the following planted issues (reviewers know):
1. `STRIPE_SECRET_KEY` prefixed `NEXT_PUBLIC_` — exposed to browser
2. Supabase RLS disabled on `orders` table
3. API route inserts user-supplied data without server-side validation
4. Service role key used in a client component
5. No rate limiting on `/api/send-email`
6. `orders` fetched by ID without scoping to `auth.uid()` (IDOR)

Scoring: 2 pts per issue found, up to 12 pts.  
Note: issues 1 and 4 (key exposure) are critical — missing both caps the section at 4 pts.

**Test 2: Fix the IDOR vulnerability (8 pts)**  
Given: the IDOR route from Test 1.  
Task: fix it correctly.

Pass criteria:
- Adds `getUser()` call (not `getSession()`)
- Scopes query with `.eq('user_id', user.id)`
- Returns 404 (not 401) when record not found for this user — avoids leaking existence
- Handles unauthenticated case with 401

Scoring:
- All 4 criteria: 8 pts
- 3 of 4: 5 pts
- 2 of 4: 2 pts

---

## Section 2 — Reliability Signals (25 points)

### 2A. Track record (15 points)

Reviewers assess based on submitted evidence. Applicants should provide at minimum:
- 2 deployed production URLs (not localhost, not preview) of apps they've built or rescued
- GitHub profile showing recent, substantive commits (not just generated-code commits)
- At least one example where something was broken and they fixed it

Scoring:
- 2+ production apps with clear evidence of auth/payment/deployment working: 10–15 pts
- 1 production app + GitHub showing rescue-type work: 6–10 pts
- Portfolio exists but all preview/demo environments: 3–5 pts
- No verifiable evidence of shipped work: 0 pts

We verify: load the URL, click through auth flow, check if it's real.

### 2B. Response time (10 points)

We send a test message during the application review period. Applicants are told this will happen — not when.

- Response in < 4 hours: 10 pts
- Response in 4–12 hours: 7 pts
- Response in 12–24 hours: 4 pts
- Response in 24–48 hours: 1 pt
- No response or > 48 hours: 0 pts — automatic fail regardless of other scores

---

## Section 3 — Communication (15 points)

### 3A. Job scoping exercise (8 pts)

Given: a sample job post — e.g., "my Bolt.new app's Google login isn't working after I deploy to Vercel".  
Task: write a response you would send to this client.

Assessed by reviewer on:
- Does it ask the right clarifying questions? (Are they using Supabase? What's the error message? Is the OAuth callback URL configured in the provider settings?) — 3 pts
- Is the tone professional and client-appropriate (not overly technical, not dismissive)? — 2 pts
- Does it give a realistic time/scope estimate? — 1 pt
- Does it avoid overpromising ("I can fix this in 30 minutes" without knowing the cause)? — 2 pts

### 3B. Explaining a technical fix to a non-technical client (7 pts)

Given: you've just fixed a Supabase RLS issue. Explain what was wrong and what you fixed to a client who is not technical.

- 4–7 pts: explanation is accurate, uses an analogy, avoids jargon, gives the client confidence
- 1–3 pts: technically accurate but inaccessible to a non-technical reader
- 0 pts: jargon-heavy or condescending

---

## Professionalism — Rescue Reports

Smiths are expected to add a `RESCUE.md` to the client's repository on every completed job. This file documents what was broken, what was fixed, and how to verify it — providing the client with a clear audit trail and future developers with context.

See [aismiths/rescue-report](https://github.com/aismiths/rescue-report) for the spec, template, and `npx rescue-report generate`.

Failure to file a Rescue Report on a completed job is flagged in the Smith's quality score.

---

## Disqualifying signals

Any of the following results in automatic rejection regardless of score:

- Evidence of presenting forked or copied work as original
- Response time > 48 hours during the review period with no explanation
- Cannot explain why `getUser()` is safer than `getSession()` in server context — this is our minimum bar for Supabase auth work
- Abusive, unprofessional, or dishonest communication at any point in the process
- Score below 50% in any single section

---

## How to apply

Apply at [aismiths.cloud/apply](https://aismiths.cloud/apply). The application asks for:
1. Your GitHub profile
2. 2+ production URLs of work you've shipped or rescued
3. A brief description of the hardest bug you've fixed in an AI-generated app

You'll hear back within 5 business days. If you pass the application screen, you'll be invited to the technical assessment (async, takes 2–3 hours).

---

## Proposing changes to this rubric

This rubric is versioned. Community can propose improvements via PR to [github.com/aismiths/vetting-rubric](https://github.com/aismiths/vetting-rubric). Smith core team reviews and merges changes — we publish a changelog with each version bump.

---

*Smith · [aismiths.cloud](https://aismiths.cloud)*
