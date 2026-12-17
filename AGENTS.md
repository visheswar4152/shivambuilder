## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)

## Netlify and GitHub workflow (reusable for future website projects)

Tooling for this project lives in `.mcp.json` (project scope) and `.claude/settings.local.json` (personal approvals, git-ignored):

- **Netlify MCP** (`netlify`): Netlify's hosted MCP server, `https://mcp.netlify.com/mcp`. Sign in once with `/mcp` → `netlify` → Authenticate.
- **Playwright MCP** (`playwright`): official `@playwright/mcp`, driving Chromium with a separate persistent profile at `~/.claude-playwright/shivambuilder`. It never reads the everyday Chrome profile, its cookies, or saved passwords. The user signs in to GitHub and Netlify once in that window; the session then persists. Never enter, read, or store passwords, one-time codes, tokens or cookies.

Rules for agents:
- Publishing to production, unlocking or overwriting the live deploy, changing DNS or nameservers, deleting deploys or data, and irreversible account changes all need the user's explicit approval first.
- Previews: create draft deploys with `netlify deploy` (no `--prod`); they do not change production.
- Keep the existing production deploy locked until the user approves a replacement.

To reuse this setup in another website project:
1. Copy `.mcp.json` entries for `netlify` and `playwright`, changing only the `--user-data-dir` name to the new project.
2. Approve both servers in that project's `.claude/settings.local.json` (`enabledMcpjsonServers`).
3. Link the local folder to the Netlify site with `netlify link --id <site-id>`, never `netlify init` for an existing project.
4. Connect GitHub through Netlify's Link repository step once, then verify with a test build.
