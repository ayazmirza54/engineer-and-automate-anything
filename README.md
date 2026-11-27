# Engineer & Automate Anything

> Understand it first. Engineer it second. Prove it works.

Two reusable, technology-agnostic agent skills for turning intent into validated engineering solutions and repeatable workflows.

## Skills

| Skill | Purpose |
| --- | --- |
| [Engineer Anything](skills/engineer-anything/SKILL.md) | Understand, design, build, test, deliver and improve a solution. |
| [Automate Anything](skills/automate-anything/SKILL.md) | Discover recurring processes, capture decision rules, validate workflows and establish authorized routines. |

## Installation (Codex)

Clone the repository and copy the skill directories into your Codex skills directory. Example for Bash:

```bash
git clone https://github.com/ayazmirza54/engineer-and-automate-anything.git
cd engineer-and-automate-anything
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/engineer-anything skills/automate-anything "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Restart Codex if necessary and select the skill using your client's skill picker (or mention its name, e.g. `$engineer-anything`). Other agents can use the SKILL.md instructions directly.

## Examples

- Engineer Anything: Write a script to automate AWS EC2 backups.
- Automate Anything: Discover and automate my recurring daily system health checks.

### Initial EC2 experiment

In an initial user-reported Codex run, Engineer Anything produced a Python backup script, IAM policy, automated tests and README. Reported tests covered tagged instance selection, duplicate prevention, retention, ownership safeguards, dry-run and failure reporting. Real AWS execution and snapshot tagging remained unverified. This is a qualitative example, not an independently validated benchmark or production-ready backup guarantee.

## Principles

Goal-first execution, evidence over assumptions, explicit verification, security by design, and honest reporting of blockers. Agent capabilities and permissions still apply; review consequential actions before execution.

Contributions and reproducible comparisons with and without the skills are welcome.
