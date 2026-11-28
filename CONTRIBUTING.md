# Contributing to the GitHub profile

The profile README describes Lê Việt Thành and showcases selected projects. Send proposed corrections or improvements to `main` from a separate branch. For a project-specific change, use that project's repository.

## Editing the profile

1. Start with [README.md](README.md). Check the title, summary and destination for any project you add or update. If it has a live demo, verify that URL separately from the repository link.
2. Preview the Markdown and embedded HTML on GitHub. Check badges, alt text, visible project names and readability in light and dark themes. Keep externally hosted assets optional to understanding the rest of the profile.
3. For changes to the animated contribution graphic, edit [snake.yml](.github/workflows/snake.yml) on `main`. The workflow generates both SVG variants on pushes to `main`, on schedule and when dispatched manually. It publishes artifacts to `output`, which should be updated by the workflow.
4. Open a focused pull request with the reason for the edit, affected links or workflow behavior and any preview evidence. Use an issue to suggest a factual correction or broken link. Keep private contact details and credential values out of contributions.

See [LICENSE](LICENSE) for reuse terms and [SECURITY.md](SECURITY.md) for private reporting.
