# Contributing to flisk-skills

## Set up and verify

Edit the source in `skills/<name>/SKILL.md`. The `.agents/skills/` entries are generated links. Run `bash scripts/refresh-agents-skills-symlinks.sh` after adding a skill. Run `node scripts/validate-skills.mjs` and `node --test scripts/validate-skills.test.mjs`.

## Submit a change

Fork the repository and create a branch from the default branch. Keep the change focused. Use a short commit subject such as `docs: clarify local setup` and sign off with `git commit -s`.

Open a pull request against the default branch. Explain what changed, link the issue, and list the checks you ran.
