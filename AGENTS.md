# ui-component-library agent notes

React component library built with Rollup, documented in Storybook.

## Verification and guardrails

Before claiming a change is done, prove it with `.cursor/skills/verify-ui-component-library/SKILL.md` (evidence in `/tmp/verify-ui-component-library-evidence/`).

| Rule | Enforced by |
| --- | --- |
| The Rollup library build succeeds (`dist/cjs`, `dist/esm`, `dist/index.d.ts`) | `npm run build` in `.github/workflows/ci.yml` |
| There is no committed lockfile (`package-lock.json` is gitignored); install with `npm install` | CI uses `npm install --package-lock=false` |
| `storybook-static/` is a committed snapshot; rebuild it with `npm run build-storybook` when stories or components change | review only |
| Never commit `.env*` or keys | `node scripts/check-repo.mjs`, run in CI |
