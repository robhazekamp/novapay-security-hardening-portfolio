# NovaPay — Spec-Driven Security Hardening on AWS with AI Agents

**Role:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · AI agents · Claude Code skills · AWS Systems Manager · CloudWatch · Linux · Git/GitHub

![Solution architecture](architecture.png)

## The problem
A payments platform deployed in my own AWS account, in an engagement based on a real fintech scenario: a serverless API plus one legacy EC2 server that pays the merchants every evening. The head of security answered an earlier infrastructure assessment with a one-page set of security rules: "Who changed what, and who approved it? From now on, these are the rules." The platform broke five of them.

## What I did
- Turned the one-page rules into the spec of the project (`specs/security-rules.md`) and into always/never rules in the agents' instructions (`CLAUDE.md`), so every request is checked against them.
- Had a read-only `security-reviewer` agent check the platform rule by rule and write the "before" table with proof.
- Directed the `infra-engineer` agent through the hardening, one change at a time: a plan with the proof and the way back for each change, my approval, the change, the verification, and a line in the change record.
- Turned the whole procedure into a reusable Claude Code skill, `/harden-server`, and proved it by running it again.

## Results
| Rule | Before | After |
|---|---|---|
| Servers reached only through SSM | SSH (22) open to the internet | Closed; SSM still works |
| Nobody logs in as root | root login allowed | Root login off |
| Nothing open to the world | Admin page (8081) open to the internet | Closed |
| Logs have a retention | API logs kept forever | 30 days |
| Error alarm on customer-facing functions | No alarm on the API | Alarm created and tested |
| Every change approved and written down | No record | `CHANGES.md`: every change, its proof, who approved it |

- **5 gaps closed, 5 approved changes, 0 outages:** the evening payouts were tested after the changes and still run.
- **A reusable skill:** its second run checked every rule and answered "Nothing left to change."

## Evidence
| What it shows | Screenshot |
|---|---|
| The "before" table, rule by rule | ![before](01-before-table.png) |
| The plan and my approval | ![plan](02-plan-and-approval.jpg) |
| The security status green | ![status](03-security-green.png) |
| The API alarm firing during the test | ![alarm](04-alarm-test.png) |
| The skill and its second run | ![skill](05-skill-second-run.jpg) |
| The before and after report | ![report](06-hardening-report.png) |

The skill: [harden-server-SKILL.md](harden-server-SKILL.md)

## How it works
1. The rules live in a spec file and in the agents' instructions.
2. A read-only agent checks, rule by rule, with proof.
3. The fixing agent proposes one change at a time; nothing changes without my approval.
4. Every change is verified and recorded; the skill repeats the whole procedure on demand.

## What I learned
- A rule an agent can't check is just a wish: turning Sam's page into yes/no checks with proof is what made the "before" table trustworthy.
- One change at a time feels slow until something breaks — then the approval, the proof and the undo for exactly one change is what saves you. Closing SSH only worked because SSM was proven first.
- A procedure you run twice should be a skill: the second run saying "Nothing left to change" is the proof the hardening actually stuck.

---
Robert Hazekamp · https://www.linkedin.com/in/robhazekamp/ · https://medium.com/@roberthazekamp/five-security-gaps-five-approved-changes-zero-outages-hardening-a-payments-platform-with-ai-97ff01f76325

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
