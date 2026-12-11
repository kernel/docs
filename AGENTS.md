# Documentation agent instructions

## Style and formatting
- Use title case for the sidebar and H1, use sentence case for H2s and below
- Use active voice and second person ("you")
- Write for a technical, software developer audience
- Use contractions ("you're", "won't")
- Use bold formatting (**example**) when referencing UI elements and backticks for `inline code`. 
- Give the user clear recommendations and next steps when possible
- To indicate required or optional user actions or the outcomes of a process, select an appropriate verb—for example, "must", "can", or "might"; avoid "should"
- Give clear recommendations and explain the 'why', not just the 'what'; if unclear, ask for clarification
- Don't use the word "please"

## Code examples
- Ensure there's a TypeScript/Javascript version and a Python version
- Use real-world parameter values in examples, not placeholders

## Automated SDK update PR
- After each Node SDK release, `.github/workflows/update-docs.yml` in [kernel/kernel-node-sdk](https://github.com/kernel/kernel-node-sdk) opens or updates the `sdk-docs-update` PR ("Docs: Update for Node SDK X")
- It only fixes existing guides and examples that a release made wrong. It doesn't write feature docs or edit `changelog.mdx`, `reference/cli*`, or `reference/mcp-server*`, and the API reference is generated from the published spec
- `.docs/audited-node-sdk-version` records the last SDK release the updater audited. The bot PR updates it; don't edit it by hand
- Before you fix a guide for an SDK change, check that PR. Push fixes to its branch as ordinary commits instead of opening a parallel PR
- The updater rebases the branch onto `main` and keeps human commits. If a human commit conflicts with `main`, the updater stops until someone rebases the branch by hand

## Cursor Cloud specific instructions

This is a Mintlify documentation site (no `package.json`). The only service is the docs preview server.

- **Run the docs site:** `mintlify dev` (serves on `http://localhost:3000` by default; auto-increments if the port is busy)
- **Lint/build:** Mintlify handles rendering; there's no separate lint or build step. Validate by running `mintlify dev` and checking pages load.
- **Config:** `docs.json` is the main Mintlify config (navigation, theme, OpenAPI spec URL, redirects).
