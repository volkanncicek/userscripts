# Security

## Reporting a vulnerability

Report privately through GitHub: **[Security → Report a vulnerability](https://github.com/volkanncicek/userscripts/security/advisories/new)**. Please do not open a public issue for a security problem.

This is a small single-maintainer project. Expect an acknowledgement within a week, and a fix pushed to `main` once the problem is confirmed, which Tampermonkey then installs as an update. The advisory is published with the fix; if no fix has shipped 90 days after your report, you are free to disclose it yourself.

## What the scripts touch

- **The pages they match, with your session.** A userscript runs inside the page, so its requests to that site carry your login. Each script's `@match`, `@include`, `@grant` and `@connect` lines are the full list of where it runs and what it may reach beyond the page.
- **Tampermonkey storage and the page's own storage.** Settings and state are saved there. A credential or a value that locates a person is read from Tampermonkey storage and never written in this repo.
- **Updates come from `main`.** Every script's update URL points at its raw file on that branch, so a commit there reaches every installed copy. That is why `main` accepts only pull requests.

## Scope

Anything that lets a page or a third party make a script act on your account without you asking, read what a script has stored, or run code of its own through a script is in scope, and so is any way to get an unreviewed change onto `main`. The security of the sites themselves and of Tampermonkey is not, nor are the scripts listed in `third-party.md`, which are installed from their own sources.
