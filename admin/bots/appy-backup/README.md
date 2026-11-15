# Appy backup (saved Sun Nov 15, 2026)

Everything needed to rebuild Appy, the 2027 new-grad job application bot, by hand on a new account.

- `profile.json`: name, title and description (title and description are blank).
- `memories.md`: what Appy has learned about Amelia's job search and how she wants applications filled, word for word.
- `routines/new-grad-job-watch.md`: the every-2-hours job watch, with its schedule and full saved prompt.
- `skills/job-application-getting-started/SKILL.md`: the setup chat used in the public template.

To rebuild:
1. Create a new bot called Appy.
2. Reconnect Notion (the "27 NG/FT" tracker) and Gmail (for application status emails).
3. Put the resume PDFs back on the bot's computer at `/workspace/resume/` (they are not in this backup).
4. Sign the bot's browser back in to Simplify, and to Microsoft careers and Amazon jobs if you still use them. Do this through a screen hand-off; don't give the bot passwords.
5. Paste the memories in.
6. Recreate the routine from its file. Its seen-postings file (`/workspace/job-watch/seen.json`) starts empty on a new computer, so the first run will treat everything as new.

Not included: chat history, connector logins, browser sign-ins, the resume files, the seen-postings history and screenshots in `/workspace/job-watch`, and the other bots (Jarvis, Stuart, Buzz, Vision, Mily, class scheduler).
