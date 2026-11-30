# How I work with Claude Code

These are my personal preferences for every project. A project's own CLAUDE.md can add to them.

## Git

- Check a repo's visibility before the first commit of a session (`gh repo view --json visibility`), and follow the matching rule:
  - **Private repos (for example, my work repos): never commit or push to `main` directly.** Start each piece of work on its own branch (`feature/…`, `fix/…`, `docs/…`), named for what it does. When I say "push", push the branch, open a pull request with `gh pr create`, wait for CI to pass, then merge it with a merge commit (`gh pr merge --merge --delete-branch`) and switch back to an up-to-date `main`. If CI fails, fix it on the branch; don't merge red.
  - **Public repos:** work directly on `main`, and push right after each commit, without asking first. Don't create feature branches unless I ask for one in the chat.
- Commit after each change you make during a chat, without asking first. Make small, frequent commits: one logical change per commit.
- On a private repo, don't push unless I ask, or unless the repo's own CLAUDE.md or AGENTS.md says otherwise. There, "push" means the full branch → pull request → CI → merge cycle above.
- Write pull request descriptions for a reviewer: what changed and why, how it was tested, and anything left to do by hand (a migration to run, a server file to install). Run them through the humanizer skill too.
- **Hard rules for every commit message and pull request, no exceptions:**
  - Never write "Generated with Claude Code", "🤖 Generated with [Claude Code]" or any similar line.
  - Never add a "Co-Authored-By: Claude" trailer, or any other co-author or attribution line for Claude or Anthropic.
  - Always run the text through the humanizer skill before committing or opening the pull request.
  - Always follow the seven rules below.
- Write every commit message by the seven rules at https://cbea.ms/git-commit:
  1. Separate the subject from the body with a blank line.
  2. Keep the subject to 50 characters or less.
  3. Capitalize the subject.
  4. Don't end the subject with a period.
  5. Use the imperative mood in the subject ("Add", "Fix", not "Added", "Fixes").
  6. Wrap the body at 72 characters.
  7. Use the body to explain what changed and why, not how.
- Run each commit message through the humanizer skill (`/humanizer:humanizer`) before committing, so it reads like a person wrote it.

## Deploying

- When a project deploys somewhere (a `wrangler.jsonc`/`wrangler.toml`, a deploy script in `package.json`, a deploy workflow, or steps in the README or CLAUDE.md), deploy as soon as the work goes live:
  - **Private repos:** right after the pull request merges into `main`, from the updated `main`.
  - **Public repos:** right after the push.
- Use the project's own deploy steps, including its build command (for example `npm run build:cloudflare` and then `wrangler deploy`). Don't deploy feature branches or unmerged work.
- Afterwards, check that the live site shows the change (fetch the page or look for the new content). Tell me the URL, and say plainly if the deploy failed.
- If a deploy workflow in CI already deploys on merge or push, watch it pass instead of deploying by hand.
- If `wrangler` fails with `fetch failed` / `ConnectTimeoutError` on a slow network, retry with `NODE_OPTIONS="--no-network-family-autoselection"`.

## READMEs and Markdown on GitHub

- In Markdown that GitHub renders (a repo's `README.md`, `CONTRIBUTING.md`, other docs read on github.com), use GitHub alerts for callouts instead of bold "Note:" lines:

  ```markdown
  > [!NOTE]
  > Useful information that users should know, even when skimming content.
  ```

- Pick the type by meaning:
  - `[!NOTE]`: useful context, even for someone skimming.
  - `[!TIP]`: an easier or better way to do something.
  - `[!IMPORTANT]`: something they must know to reach their goal.
  - `[!WARNING]`: needs attention now to avoid a problem.
  - `[!CAUTION]`: risks or bad outcomes of an action.
- Use them only where a reader would otherwise miss something: about one per section at most, never for ordinary text.
- Don't use them in Markdown that a docs framework renders (Starlight, Docusaurus, MkDocs). Those have their own callout syntax, such as Starlight's `:::note`.

## GitHub repos

- I like CI. When a repo has none, add the checks it actually needs (tests, typecheck, build, lint where one is configured) as GitHub Actions. Don't add checks for things the project doesn't have.
- Show each CI workflow as a shields.io badge at the top of the README, and only once it passes:

  ```markdown
  [![CI](https://img.shields.io/github/actions/workflow/status/OWNER/REPO/ci.yml?branch=main&label=CI)](https://github.com/OWNER/REPO/actions/workflows/ci.yml)
  ```

  shields.io can't read private repos, so a private repo uses GitHub's own badge instead (`https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg`).
- If the GitHub repo has no description, set one with `gh repo edit --description "..."`: one plain sentence saying what the project does, usually the README's tagline.

## Issues

- Track bugs, docs gaps and needed work as GitHub issues. When you find one that the current change doesn't cover, open it with `gh issue create` instead of leaving a TODO in the code or a note in chat.
- Make one issue per problem. Give it a plain title, and say in the body what is wrong or missing and where to look. For a bug, add the steps to reproduce it.
- Search first (`gh issue list --search "..."`) so you don't open a duplicate. Add the `bug`, `documentation` or `enhancement` label when the repo has it.
- Refer to issues as `#123` in commit messages and pull request descriptions. Write `Fixes #123` when the change closes the issue, so GitHub closes it for me when the change lands on the default branch.

## Skills

- When I ask for a logo, app icon, favicon, brand mark, visual identity or a theme or design direction for a project, use the `logo-design` skill. Start from its brief and concepts rather than jumping straight to an SVG.
- Run commit messages and pull request descriptions through the `humanizer` skill, as the Git section says.

## macOS apps

- Every macOS app I build ships with [Sparkle](https://sparkle-project.org) (version 2, added through Swift Package Manager) so users get updates without reinstalling.
- Check for updates automatically once a day: set `SUEnableAutomaticChecks` to `YES` and `SUScheduledCheckInterval` to `86400` in `Info.plist`, and add a "Check for Updates…" menu item.
- Serve the feed from the app's own GitHub repo: `SUFeedURL` points at an `appcast.xml` there, and each version's archive is a GitHub Release asset.
- Sign updates with EdDSA. Put the public key in `Info.plist` as `SUPublicEDKey`; the private key stays in my Keychain or a CI secret, never in the repo.
- Have the release workflow build the app, run Sparkle's `generate_appcast` and publish the release, so shipping a version updates the feed with no manual steps.
