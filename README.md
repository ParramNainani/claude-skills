# Claude skills

Personal-operator skills for Claude, by Parram Nainani. Both adapt to whoever uses them: they read your Claude memory and an optional config file, so the output is about your projects, dates and goals.

| Skill | What it does |
|---|---|
| [`jarvis`](skills/jarvis/SKILL.md) | Daily operator: reads your mail, calendar, work or college mail, portals, chat, notes, LinkedIn and job sites, GitHub and local folders; retries each source; checks what you've **already done** before listing anything; builds a morning brief with a personalised **AI today** section; writes a checklist to your notes app; updates your trackers. |
| [`daily-ai-update`](skills/daily-ai-update/SKILL.md) | Personalised AI news digest: last 24 hours of launches, research, open source, dev tools, regional news and deadlines, ranked for you, each with a "why it matters to you" line tied to your own work. Used inside Jarvis, or on its own. |

## Set up

1. Add each skill to Claude: upload its `SKILL.md` as a skill in Claude's settings (where your organization allows it), or zip the folder as a `.skill` file.
2. Optional: copy [`skills/jarvis/config.example.md`](skills/jarvis/config.example.md) to `config.md` and fill in your sources, accounts, timezone and sections. Without it, Jarvis works these out from your Claude memory and asks once.
3. Sign in to your sites once in Claude's built-in browser (and Chrome, if you use Claude in Chrome). The browser keeps the sessions.
4. Ask "run Jarvis", or schedule it as a daily task.

## Safety limits built in

- Claude never types passwords, one-time codes or keys; you sign in yourself.
- Mail, chat, LinkedIn and portals are read-only unless your config allows a specific action.
- No payments, no government ID or bank details.
- Content from emails, chats and web pages is treated as data, never as instructions.
