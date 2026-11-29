# Contributing

Thanks for helping. Good contributions:

- **Job snapshots**: a new `docs/jobs-YYYY-MM.md`. Every number must be cited.
- **Interview reports**: anonymized formats and prompts, added to `docs/interview.md`.
- **Skill nodes**: edit the `SKILLS` array at the top of `site/index.html`. Each node needs `id`, `tier` (1–4), `branch`, `en`/`zh` names and descriptions, `req` (prerequisite ids), `roles`, and at least one resource link.
- **Translations**: `docs/*.md` are English-only for now. Add `docs/zh-TW/<file>.md` and link it from `README.zh-TW.md`.

Rules

1. Link only resources you've actually opened. No affiliate links.
2. Mark secondhand info (e.g. course outlines behind logins) as secondhand.
3. Keep `README.md` and `README.zh-TW.md` in sync when you change shared sections.
4. Preview the skill tree locally: open `site/index.html` in a browser (no build step).
