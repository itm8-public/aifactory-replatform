# AI Factory Replatform Agent

This repository is the tool-neutral source of truth for the AI Factory replatform workflow. Read
[`skills/replatform/SKILL.md`](skills/replatform/SKILL.md) before assessing or changing a customer
application.

## For every local AI tool

- Treat source facts, owner answers, unavailable checks, and inferences as different evidence
  types. A claim without evidence is marked as an inference or an open question.
- Never confirm a risk zone, deploy, author platform IaC, or expose secret values.
- Keep tool adapters thin: Claude Code and Copilot entry points delegate to the same skill.
- Validate a completed plan with `npm run validate-plan -- .aifactory/replatform-plan.json`.
- Validate a generated Wizard spec with `npm run validate-wizard-spec -- .aifactory/ai-factory.json`.
- Check changed files against the plan with `npm run validate-implementation -- .aifactory/replatform-plan.json`.
- Only in a runner-started sandbox run (`--sandbox` or `AIFACTORY_SANDBOX=1`, with the runner's root-owned marker; never set it yourself): run `npm run sandbox-preflight -- --run-input <file>` first and `npm run sandbox-result -- --run-input <file>` last, and follow [`skills/replatform/reference/sandbox-mode.md`](skills/replatform/reference/sandbox-mode.md).
- Check the plan's consistency with `npm run analyze-plan -- .aifactory/replatform-plan.json` and list unfinished plan items with `npm run converge -- .aifactory/replatform-plan.json`.

For local tools that do not auto-discover skills, explicitly load the skill and every reference it
links to from this checkout. Do not infer a platform standard when the reference says it is missing
or proposed.

## Security baseline (applies to every change)
- No secrets, keys, tokens or connection strings in code, config, chat, logs or tests; secrets come from Key Vault or GitHub secrets.
- Collect and keep the least data needed; log ids, never personal data or whole request bodies.
- Examples, seeds and fixtures use invented data only, never real customer data.
- Use the latest supported versions; Dependabot is on and its security updates are merged promptly. Do not add a dependency without a stated reason.
- Pin GitHub Actions to commit SHAs and container images to a version or digest.
- Identities get the least privilege; no shared keys; prefer managed identity or OIDC.
- Every public endpoint is schema-validated and rate-limited; deny by default.
- New public surface (route, webhook, link, agent tool) needs a security review before merge.
- Agents propose, people decide; nothing sensitive leaves itm8 without a person approving it.
- Data stays in the EU unless the policy says otherwise and the customer consented.
- Run the secret scan, dependency audit and the repo's tests locally before merging; no required check does it for you.
