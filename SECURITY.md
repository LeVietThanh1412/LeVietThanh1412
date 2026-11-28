# Security policy

This repository builds the public GitHub profile. [README.md](README.md) loads badges, images and project links. The [Snake workflow](.github/workflows/snake.yml) generates light and dark SVGs and writes the generated files to the `output` branch.

## Scope

- Report unexpected publication or modification of the profile or generated branch, exposure of a repository credential, and URLs in the profile that retrieve misleading content or lead readers to impersonation pages.
- Review any change to the Snake actions, event triggers, token permissions or publish destination against their purpose. The workflow needs repository write access to publish generated SVGs to `output`. Keep credentials out of the generated artifacts, README and logs.
- If an issue belongs to a linked project or external badge service, report it to that service or project. Mention the profile separately if the link or embed needs to be removed.

## Private reporting

Email [thanhdevuetvnu2024@gmail.com](mailto:thanhdevuetvnu2024@gmail.com), or use [Security Advisories](https://github.com/LeVietThanh1412/LeVietThanh1412/security/advisories) if **Report a vulnerability** is available. Include the affected commit or workflow run, the URL or SVG path involved and the observed effect. Share only redacted logs and screenshots. Keep credential values and private account information out of issues and pull requests.

The report will be assessed against the current `main` branch and the relevant `output` revision when available. Ordinary corrections to wording, project links or visual layout can go through the contribution process.
