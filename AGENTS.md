# AGENTS.md

privacidad-cr: practical privacy guide for people in Costa Rica (Ley 8968), in Spanish. **Kind: ⚙️ docs.** **Public repo.**

General rules: `~/code/agent-kit/rules/personal.md`.

## Writing rules

- Costa Rican Spanish, "usted", plain words, no jargon.
- Every legal claim cites the article of Ley 8968 (or its reglamento) so readers can check it. No citation, no claim.
- Not legal advice: keep the note in the README and never write as a lawyer.
- Templates in `plantillas/` are ready to send: placeholders in `[CORCHETES]`, nothing personal.
- Keep the README table of contents and its ✅/🚧 status in step with the files.

## Checks before a PR

- `gitleaks git . --log-opts=origin/main..HEAD`
- Links work (relative links to files in this repo).

## Don'ts

- No real names, ID numbers, emails or cases of real people, including mine.
