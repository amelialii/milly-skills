# Stuart backup

Stuart is Amelia's lab research assistant in Grok Bot (yellow clover avatar). He keeps her on top of work in the Golden & Heshmati lab. He reads her Notion lab notebook (the "lab notebooks" gallery, one page per quarter, e.g. "26 AU") and the lab Slack (read-only), catches her up on demand, and answers Jarvis when Jarvis asks what's new with research.

Backup taken Nov 15, 2026.

## What's here
- `profile.json`: name, title and description. Title and description are blank.
- `memories.md`: all profile memories, word for word, grouped by topic.
- `routines/`: none (see routines/README.md).
- `skills/research-assistant-getting-started/SKILL.md`: the first-run setup chat written for the public template.

## How to rebuild Stuart
1. Create a new bot in Grok Bot, name it "Stuart", and give it a yellow clover avatar if you like.
2. Paste the contents of `memories.md` into its chat and ask it to save them as profile memories, or import them from memory settings.
3. Connect Notion so it can read and edit the 26 AU page.
4. Sign the bot's browser into the "Golden & Heshmati Labs" Slack. There's no Slack connector, so it reads Slack through the browser. Remind it that Slack is strictly READ-ONLY.
5. Add skills from `skills/` if you want them.
6. Don't create routines. Stuart responds on demand only.
7. Tell Jarvis the new bot's name so lab check-ins still route to it.

You can also import the public template made on Nov 15, 2026. It has the generic setup without your personal details, and you'd add these memories on top.

## Not included
- Chat history with Stuart, and the dated journal/log notes (meeting summaries, Slack catch-ups).
- Logins and sign-ins, including the Slack browser session and the Notion connection.
- Any email inbox.
- Files on the bot's computer.
