# Vulnerability Reporting Skills

I built these two skills for my own disclosure work. I wanted to keep reports concise without losing the conditions a maintainer needs to reproduce a finding.

```sh
npx skills add turboflexer/skills
```

## Skills

| Skill | What it does |
| --- | --- |
| [review-vulnerability-evidence](skills/review-vulnerability-evidence/SKILL.md) | Checks a draft or single claim against original logs, source and PoCs (without running them). Leaves the draft untouched and returns a scoped assessment with a verdict: **Ready**, **Limited** or **Hold**. |
| [write-vulnerability-reports](skills/write-vulnerability-reports/SKILL.md) | Drafts or revises a report from original evidence (preserving sound wording). Outputs the report body, separate form answers and private notes when needed. |

- **Use one or both:** Use the writer directly if you’re already sure of the finding, or run the reviewer first. When using both, still pass the original records to the writer alongside the assessment.
- **Supported formats:** GitHub private reports, repository advisories, VulnCheck, Wordfence, Bugcrowd and general Markdown. An attached form takes priority over built-in templates.
- **Scope:** Both work from existing evidence. Neither runs tests, contacts maintainers, files reports or publishes advisories. Only share evidence with an agent you’re authorized to use, and keep private reports out of public issues and PRs.

## Example

**Starting draft (ACME Inc.)**

> Audit Readers can access other users’ archived files in ACME Archive 3.8.1 and 3.8.2.

**1. `review-vulnerability-evidence`**

```text
Use review-vulnerability-evidence to check my ACME draft against the attached logs and source.
What can I claim about file access and affected versions?
```

Result: **Limited**. Filename disclosure in 3.8.1 is supported, reading files isn’t, and 3.8.2 was only checked in source.

**2. `write-vulnerability-reports`**

```text
Use write-vulnerability-reports to draft a private GitHub report from the original records and the review.
Include Bob’s comparison account, the failed file reads and the source-only check for 3.8.2.
```

Result:

> **Audit Readers with `ShowArchiveIndex` can see filenames in another user’s archive**
>
> Tested on ACME Archive 3.8.1 with two Audit Reader accounts lacking `ReadArchivedFiles`:
>
> - **Alice** (admin-granted `ShowArchiveIndex`, off by default): saw two filenames in another user’s archive index; opening either file returned “Access denied.”
> - **Bob** (without `ShowArchiveIndex`): couldn’t open the index.
>
> The index query is unchanged in 3.8.2 source; I haven’t run 3.8.2.

## Installation

The command at the top uses the [Skills CLI](https://github.com/vercel-labs/skills) and installs to the current project (`-g` for user-wide, `--list` to inspect first). Pick one method per agent to avoid duplicate copies.

<details>
<summary>Skills CLI by agent (Google Antigravity, Pi, OpenCode, Cursor, GitHub Copilot, Gemini CLI)</summary>

| Agent | Project install |
| --- | --- |
| Google Antigravity | `npx skills add turboflexer/skills -a antigravity` |
| Pi | `npx skills add turboflexer/skills -a pi` |
| OpenCode | `npx skills add turboflexer/skills -a opencode` |
| Cursor | `npx skills add turboflexer/skills -a cursor` |
| GitHub Copilot | `npx skills add turboflexer/skills -a github-copilot` |
| Gemini CLI | `npx skills add turboflexer/skills -a gemini-cli` |

These are [documented Skills CLI targets](https://github.com/vercel-labs/skills/blob/main/docs/agents.md). I haven’t tested both skills end to end on every agent.

</details>

<details>
<summary>Codex, Claude Code and Hermes Agent</summary>

Codex:

```sh
codex plugin marketplace add turboflexer/skills
codex plugin add vulnerability-reports@turboflexer-skills
```

Claude Code (inside a session):

```text
/plugin marketplace add turboflexer/skills
/plugin install vulnerability-reports@turboflexer-skills
```

Hermes Agent:

```sh
hermes skills tap add turboflexer/skills
hermes skills install turboflexer/skills/review-vulnerability-evidence
hermes skills install turboflexer/skills/write-vulnerability-reports
```

The Codex and Claude Code commands use this repository as the marketplace. The plugin isn’t listed in any third-party marketplace.

</details>

<details>
<summary>Manual install</summary>

Copy either or both folders from [skills/](skills/) intact so each skill can find its references, templates and scripts.

- [Google Antigravity](https://antigravity.google/docs/skills/) and [Pi](https://docs.pi.dev/latest/skills): `.agents/skills/` in your project root
- [OpenCode](https://opencode.ai/docs/skills/): `.opencode/skills/` in a project or `~/.config/opencode/skills/` globally

</details>

## Optional helpers

Python 3.10+ standard library only; both skills work without them.

- [compare_numbers.py](skills/review-vulnerability-evidence/scripts/compare_numbers.py): compares numeric values against explicit thresholds.
- [check_package.py](skills/write-vulnerability-reports/scripts/check_package.py): checks saved report files against originals and supported form constraints (URLs, 40-hex hashes, field labels, required answers, length limits). Passing [saved-file checks](skills/write-vulnerability-reports/references/saved-package.md) does not verify that the vulnerability claim is correct.

Version 1.7.0 · [MIT license](LICENSE)
