# Agentic workflow instructions

- Read the workflow source, generated lock, and relevant repository content before
  changing or running a workflow.
- For `update-github-info`, use Mona's notes, the configured GitHub Blog and
  Changelog for factual claims, and Awesome Copilot workflows for workflow
  examples. Verify claims against their sources and include direct source links
  and publication dates when available.
- Limit website content edits to `site/content/github-info.md`. Use the configured
  `create-pull-request` safe output; do not write directly to `main` or merge its
  generated pull requests.
- Keep the network allowlist, safe-output file restrictions, and other workflow
  security controls intact. Never retrieve or expose secret values.
- After workflow source changes, compile with `gh aw compile` and review the
  source and generated lock together. Publish them together; do not substitute a
  diagnostic lock for the production lock.
- Diagnose from existing run evidence first. A successful run with skipped
  activation/agent jobs did not execute the agent. Do not dispatch or create,
  close, or reopen a pull request without explicit user authorization.
- The `update-github-info` `skip-if-match` search can match unrelated PR titles
  containing “Mona” despite the bracketed `[mona]` prefix query. Confirm which PR
  matched before treating a skipped run as evidence of an existing content update.
