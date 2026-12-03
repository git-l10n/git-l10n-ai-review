# Git Localization AI Review

This repository archives AI-generated translation review reports for the [Git localization project](https://github.com/git-l10n/git-po).

It provides a centralized, version-controlled collection of automated review results to help translators and maintainers identify potential translation issues and improve the quality of Git localizations.

## Repository Structure

```text
.
├── README.md
└── 2.98.0/
    └── ai-review-id-v1.md
```

Reports are organized using the following naming convention:

```text
<git-version>/ai-review-<language>-v<iteration>.md
```

For example, [`2.98.0/ai-review-id-v1.md`](2.98.0/ai-review-id-v1.md) contains the first AI-generated review report for the Indonesian localization of Git 2.98.0.

## Review Reports

Each report may include:

- Overall review score and statistics.
- Issues classified by severity (P0: Critical, P1: Major, and P2: Minor).
- Descriptions of translation issues.
- Suggested translation corrections.

AI-generated review results are advisory and do not replace human review or the judgment of localization maintainers.

## AI Review Prompt

Run this prompt in a [git-po](https://github.com/git-l10n/git-po) checkout:

```text
Review the translation quality introduced by the latest commit, following
po/AGENTS.md. Write issue descriptions in English so that maintainers who are
not native speakers of the language can confirm them. Quote source and
translated text as-is; use other local-language text only where necessary.
```

For a different range, replace the first sentence, for example:

- `Review changes to po/XX.po since commit <commit>.`
- `Review po/XX.po changes in commit <commit>.`

Finally, generate the report:

```shell
git-po-helper agent-run review --report po
```

## Why a Repository Instead of Gists?

The primary reason is to simplify sharing and avoid visibility mistakes. Publishing each review report as a separate Gist requires creating a new Git repository each time and choosing its visibility. Accidentally creating a secret Gist makes the report harder for other contributors to discover, and those without its link cannot readily find it.

By publishing reports in a single public repository, contributors can access them through a common location without having to configure visibility for each new report.
