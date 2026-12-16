# Apply AI rules

- Follow the [desktop-first layout rules](../../.claude/form-factor.md). Verify at 1440×900 first, then around 375px.
- For résumé work, consult the relevant [style](../resume-style.md), [editing](../editable-resume.md), [ATS scoring](../ats-score.md) and [anti-fabrication](../anti-fabrication-review.md) decisions.
- Read nearby tests first. Colocate unit tests and keep Playwright scenarios in `e2e/`. Generating a résumé through onboarding makes a live OpenAI call.
- Generate Drizzle migrations in `migrations/` with `npm run generate`. Never use `npm run db:push`.
- Run `npm run typecheck && npm run lint && npm run test` for code changes. Set `TEST_DATABASE_URL` only to a dedicated disposable database. The suite truncates tables between cases. Without that variable, database tests skip locally. In Shopfloor, investigate any skipped database tests.
