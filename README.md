# Smith Vetting Rubric

The public criteria Smith uses to evaluate and approve AI builders ("Smiths").

→ **[Read the full rubric](RUBRIC.md)**

---

## Why this is public

Most platforms keep their vetting criteria secret. We don't, for three reasons:

**For clients:** "Vetted Smith" means something specific and verifiable. You can read exactly what we tested and how they scored.

**For applicants:** You can study the rubric, prepare, and apply when you're ready. Higher pass rate, better Smiths.

**For the industry:** If "Smith-certified" becomes a meaningful signal, the rubric is the spec. We want the community to help us make it better.

---

## What it covers

- **Technical Assessment (60 pts):** Auth (Supabase SSR, OAuth patterns), Stripe webhooks, security audit (RLS, key exposure, IDOR, rate limiting)
- **Reliability Signals (25 pts):** Track record of shipped production work, response time
- **Communication (15 pts):** Job scoping, explaining technical fixes to non-technical clients

Pass threshold: 70/100. No section may score below 50% of its maximum.

---

## Contributing

See something wrong, outdated, or missing? Open a PR.

- Test criteria should be specific and reproducible
- Scoring should be deterministic where possible (less room for reviewer bias)
- Disqualifying signals should reflect genuine red flags, not edge cases

PRs are reviewed by the Smith core team. We publish a changelog with each version bump.

---

## Apply

[aismiths.cloud/apply](https://aismiths.cloud/apply)
