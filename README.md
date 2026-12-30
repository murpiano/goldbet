# Goldbet QA

Exploratory testing of Goldbet registration and sign-in. Reproducible findings, screenshots and browser evidence help reviewers reproduce and prioritise the issues.

[![Git checks](https://github.com/murpiano/goldbet/actions/workflows/kysaro.yml/badge.svg)](https://github.com/murpiano/goldbet/actions/workflows/kysaro.yml)&emsp;[![License: MIT](https://img.shields.io/badge/license-MIT-informational)](LICENSE)

[About](#about)&emsp;[Report](reports/registration/REPORT.md)&emsp;[Rough edges](#rough-edges)

## About

The [Russian-language report](reports/registration/REPORT.md) covers the registration and sign-in assignment on 30 December 2026. It contains four confirmed defects and one reproducible UX observation requiring product clarification. Each has reproduction steps, actual and expected behaviour, proposed severity and priority, and evidence.

Start with [GB-001](reports/registration/bugs/GB-001.md): declining the registration agreement silently prevents the sign-in form from submitting.

## Testing

The report records interactive browser exploration. This repository does not run automated tests against the external website.

Git metadata checks require Node.js 24 and npm:

```bash
npm ci
npx --no-install kysaro -m "docs: update registration report"
npx --no-install kysaro branch docs/registration-report
git diff --check
```

GitHub Actions checks commit messages and publication hygiene. The report documents the tested environment and limits separately from these repository checks.

## Rough edges

- Successful account creation, email/SMS delivery, completed social sign-in and authenticated sessions were not verified without controlled test accounts.
- Mobile layouts were checked as browser viewports, not on physical phones. Screen-reader semantics were inspected, but NVDA and VoiceOver were not run.
- Findings describe the observed website during the recorded session. The site can change independently of this repository.
- The MIT license covers original report text and repository tooling. Goldbet screenshots, logos and other third-party content retain their respective rights and are included as testing evidence.

---

<a href="https://github.com/murpiano"><img src="resources/murpiano-signature.gif" alt="Authored by murpiano" height="95"></a>
