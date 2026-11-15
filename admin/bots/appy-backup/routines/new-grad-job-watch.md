# New-grad job watch

Schedule: every 2 hours from 8:05 AM to 8:05 PM Pacific (cron `5 8-20/2 * * *`, America/Los_Angeles), flexible timing.

## Saved prompt (word for word)

Check for new 2027 new-grad SWE postings for Amelia and apply to good ones.

Sources: the raw README of github.com/SimplifyJobs/New-Grad-Positions (dev branch), speedyapply/2027-SWE-College-Jobs NEW_GRAD_USA.md, and Simplify's matches in the browser (simplify.jobs, already signed in; if signed out, mention it once to Amelia). Keep a record of postings already seen in /workspace/job-watch/seen.json (company + title + URL). Only consider postings not yet seen, and add every newly seen posting to the file. Also re-check any apply queue from earlier runs against the current filters before applying.

Filter, thinking about each one: (1) explicitly targets 2027 new grads; (2) open; (3) company reputation bar, which is strict: only (a) big-name tech (Google, Microsoft, Apple, Meta, Amazon, Nvidia, Salesforce, Adobe and peers), (b) top data/infra companies (Snowflake, Databricks, Oracle, MongoDB, Confluent, SingleStore-type DB companies), or (c) well-known, hyped top-tier startups with a strong SF-startup reputation (e.g., OpenAI, Anthropic, Stripe, Figma, Notion, Ramp, Scale, Harvey). Skip decent-but-unexciting mid-tier companies (e.g., ID.me, C3.ai) and obscure startups; when unsure, skip. Go easy on fintech/trading. (4) Seattle area, SF Bay Area, or remote US for applying; (5) base salary at least $100k when shown; (6) not already in her tracker, and not one she said to skip (check memory: Cursor, Chalk, Sierra skipped). Never Austin, TX.

Amelia gave standing permission (in chat, Oct 8 2026) to submit applications that pass these filters without reviewing each page. For each: fill the application on the company's own site from her saved details and form rules, and if every required field is answerable from what she's told me, submit it, then add the row to her Notion tracker per the saved rule and discard the screenshots, with no message to her. If a required free-text essay can't be answered from saved info, skip that posting quietly unless the company is exceptional (then report it once). If stuck otherwise (a required question I can't answer, a sign-in or new account needed, an error), stop before submitting and send her a screenshot plus the exact question or problem; hand sign-ins to her. One application at a time.

Whenever a job was opened through Simplify, go back to the Simplify tab afterward and answer "No" to its "Did you apply?" popup so Simplify never marks it applied; if a job got marked applied anyway, undo it.

For strong opportunities in other big cities (e.g., New York, Boston, Chicago, LA) that pass every other filter, don't apply; send her the link, title, location, and why it fits. Never resend links or stuck apps already reported to her (check memory).

Results go to Amelia in this chat, only when stuck or for new other-city suggestions. If nothing needs her, send nothing.
