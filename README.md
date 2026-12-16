# Vulnerability Reports

Two agent skills for coordinated disclosure. Use them together to turn existing evidence into a report, or use either one on its own.

| Skill | Give it | Get back |
| --- | --- | --- |
| [Review Vulnerability Evidence](skills/review-vulnerability-evidence/SKILL.md) | A claim or draft, the original records and any relevant source code | An assessment of what the evidence supports, what remains uncertain and whether the report is ready at the requested scope |
| [Write Vulnerability Reports](skills/write-vulnerability-reports/SKILL.md) | The original evidence, any assessment and the recipient’s requirements | A report body and any separate form answers, with private preparation notes kept apart |

The writer supports GitHub private vulnerability reports, repository advisories, VulnCheck, Wordfence, Bugcrowd and general Markdown. A supplied form takes precedence over the built-in templates.

## Example

Suppose a draft says that a data export completed. The only record is a log line showing that the server accepted the export request. The reviewer can flag the missing completion record. The writer can then describe exactly what the log shows and keep the open question in the preparation notes.

Try these prompts with your own materials.

> Use `review-vulnerability-evidence` to compare my draft with the attached records. Which conclusions are supported, and what would settle the remaining questions?

> Use `write-vulnerability-reports` to revise the draft for the attached form. Check the original records alongside the assessment. Keep my private notes separate from the text I’ll submit.

Both skills work from existing material. They leave product testing, contacting maintainers, filing and publication to you. Only share evidence with a host you’re authorized to use. Keep confidential reports and attachments out of public issues and pull requests.

## Installation

### Codex

```sh
codex plugin marketplace add turboflexer/skills
codex plugin add vulnerability-reports@turboflexer-skills
```

### Claude Code

```text
/plugin marketplace add turboflexer/skills
/plugin install vulnerability-reports@turboflexer-skills
```

### Hermes Agent

```sh
hermes skills tap add turboflexer/skills
hermes skills install turboflexer/skills/review-vulnerability-evidence
hermes skills install turboflexer/skills/write-vulnerability-reports
```

### OpenCode and manual installation

Copy either or both directories under [skills](skills/) into your agent’s skills directory. Keep each folder intact so the skill can find its references, templates and helpers. For OpenCode, use `~/.config/opencode/skills/` for personal use or `.opencode/skills/` for a project.

## Optional helpers

Both scripts use the Python 3.10+ standard library.

- [compare_numbers.py](skills/review-vulnerability-evidence/scripts/compare_numbers.py) compares numeric values against explicit thresholds.
- [check_package.py](skills/write-vulnerability-reports/scripts/check_package.py) checks saved files against supplied originals and supported form constraints. The [verification guide](skills/write-vulnerability-reports/references/saved-package.md) describes the checks and their limits. A passing result says nothing about whether the underlying claim is true.

Version 1.7.0 · [MIT license](LICENSE)
