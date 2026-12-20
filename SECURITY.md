# Security reporting

The Null welcomes responsible reporting of genuine security vulnerabilities. This repository is public; issues, comments and pull requests are not appropriate channels for confidential security reports.

## Where to report

Email **[info@nullctf.cc](mailto:info@nullctf.cc)** with the subject `[SECURITY] Brief vulnerability summary`. If the official website publishes a more specific vulnerability disclosure contact or policy, follow that policy.

If GitHub's private vulnerability reporting is enabled for this repository, the **Report a vulnerability** option may also be used for issues specific to this repository. If it is not available, use the email contact above.

Do not post a public issue, even if you believe the vulnerability is low severity.

## What to include privately

- A concise description and affected feature or endpoint.
- Environment and approximate date observed, including timezone.
- Minimal reproducible evidence obtained through authorized testing.
- Potential impact, necessary preconditions and any suggested mitigation.
- Preferred contact method if follow-up is needed.

Minimize sensitive information. Do not send passwords, API keys, session tokens, real participant records, challenge flags or unnecessary copies of personal data. Ask for an appropriate secure transfer method if sensitive evidence cannot be safely redacted.

## Testing boundaries

The official Vulnerability Disclosure Policy (VDP) on [nullctf.cc](https://nullctf.cc) governs scope and authorization. This document does not expand that scope or grant permission to test the platform, hosting provider, payment providers, third-party services, or other participants' accounts.

- Test only systems and activities expressly authorized by the applicable policy.
- Stop when sufficient evidence exists; avoid accessing or altering data belonging to others.
- Do not cause service disruption, conduct social engineering, attempt persistence, or perform destructive testing.
- Do not access, redistribute or publish confidential challenge material or participant information.
- If authorization is unclear, obtain written clarification before testing.

## Supported targets

| Target | Reporting route |
| --- | --- |
| Current closed-beta platform | Official VDP and private security contact |
| This public community repository | Private vulnerability reporting if enabled, or security contact |
| Historical releases or external services | Confirm scope and authorization first |

## Coordinated disclosure

The maintainers will assess reports according to impact, reproducibility and authorization. Response and remediation timelines depend on the report and available resources; no fixed service-level deadline, bounty, safe-harbor commitment or reward is promised here.

Please coordinate any proposed disclosure with the maintainers and avoid publishing details that could expose users or facilitate exploitation before a fix is available.

For ordinary functional bugs that do not affect security or privacy, use the public bug-report form.
