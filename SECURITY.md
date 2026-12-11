# Security

seijaku is a theme: it renders static HTML at build time and runs no server. The parts that matter for security
are the templates (which escape what they print), the scripts it ships, and its promise to make no request to a
third party.

## Reporting a vulnerability

Report it privately through GitHub: the **Security** tab of this repository, then **Report a vulnerability**. Please
include the affected template or script, the Zola version, and the steps to reproduce.

You can expect an answer within a week. Fixes go to the `main` branch, and the [changelog](CHANGELOG.md) names
them once they are out.

## In scope

- Markup injection through front matter, data files, or configuration that a template prints without escaping.
- Script behaviour that sends data anywhere, or stores more than the documented colour-scheme choice.
- Anything that breaks the no-third-party-requests promise.

Content on raskell.io itself, and the infrastructure that serves it, are out of scope here.
