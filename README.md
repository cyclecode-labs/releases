# CycleCode

**Local-first desktop LLM orchestrator for software engineering — turn an idea into a project you can understand, check, and review.**

CycleCode (also written as Cycle Code) is a local-first desktop **LLM orchestrator and AI coding agent workspace** for developers and small teams. It coordinates specialized AI roles across the software development lifecycle (Discovery, Vision, PRD, Architecture, Work Items, scoped implementation in Git worktrees, and verification) with explicit human approval gates — so you agree on the design and review bounded code changes before accepting them.

This is the official release and feedback repository. Application source code is maintained privately.

[Tool overview](https://vedacarrier.com/en/tools/cyclecode?utm_campaign=vc-first-run-en-github&utm_source=github&utm_medium=referral) · [Project space and development log](https://vedacarrier.com/en/projects/cycle-code)

**Latest published preview: 0.1.0-preview.13.** [Download CycleCode](https://github.com/cyclecode-labs/releases/releases/tag/0.1.0-preview.13) · [Release notes](release-notes/0.1.0-preview.13.md) · [First project walkthrough](GETTING-STARTED.md)

Preview.13 includes Windows x64 builds and macOS builds for Apple silicon and Intel. Check the [release assets](https://github.com/cyclecode-labs/releases/releases/tag/0.1.0-preview.13) for available formats. Read the [installation notes](INSTALL.md) before running a Windows build.

The Windows builds are unsigned. Windows shows an unknown-publisher warning when you start them. Compare your download with the release's `SHA256SUMS` file: this shows the file is intact, but it does not prove who published it. If Smart App Control or your organization's policy blocks unsigned applications, the build cannot be installed on that computer. Do not switch a protection off to run it.

### Try one small task

1. **Choose a build.** Windows x64 offers an installer and a portable executable. On macOS, choose the DMG or ZIP marked `arm64` for Apple silicon. For Intel Macs, look for a file marked `mac-x64`.
2. **Connect one AI provider.** Use an account you already have. Provider charges may apply. Check the connection and use **Assign to unconfigured roles**. Git and the build tools for your stack are separate prerequisites for implementation.
3. **Create a practice project.** Choose **Create project** and a new folder. Try this brief in Discovery:

> Design a React checklist. When there are no tasks, show “No tasks yet” and an “Add task” button. Keep tasks in memory. Leave accounts and remote storage out of scope. Save a draft for review.

Read the draft before approving it. Does it keep data in memory? Does it tell you what happens after the first task is added? Continue with the [first project walkthrough](GETTING-STARTED.md) to plan, implement and review a change.

**New in preview.13.** Before the first prototype, Auto asks how your product should look; one click leaves it to the designer. Auto corrects a start command that does not work, and when Node.js, Java or Git is missing it says what to install and from where, then continues the same run after you install it. Setup asks to allow the build tools, and CycleCode builds the Project bootstrap tasks it adds by itself.

**Since preview.12.** Screens, questions and messages use plainer words and show fewer internal codes. **Continue automatically** lets Auto pick up a project you already started and carry it through to a package.

## From Idea To Reviewed Change

![Workflow overview: define an idea, agree on product artifacts, plan a bounded task, implement in a worktree, and review validation before accepting the Git result.](assets/workflow.svg)

*Workflow illustration, not an application screenshot or evidence of a completed run.*

For example, start with “a shared checklist for a small team.” Clarify the users and requirements, review a prototype and Architecture, then choose one Work Item with explicit acceptance criteria. Review its diff and recorded checks before accepting the result. The [walkthrough](GETTING-STARTED.md) explains the steps and where approval is needed.

## Why Use CycleCode?

- **Keep the reason for a change connected to the code.** Product artifacts, Stories, Acceptance Criteria and Work Items carry the context across specialized roles. Plan coverage makes gaps visible.
- **Review bounded changes.** Explicit approval gates and Git worktrees let you inspect the proposed scope and resulting diff before accepting a candidate.
- **Check results against the project.** Versioned Run Profiles define project commands; approved project test profiles become mandatory checks for newly prepared development and repair candidates. A manual Run/Test result is separate from Work Item acceptance evidence.

Start with an idea, or bring an existing repository for analysis and backlog preparation before authorizing scoped changes. Work Items run in Manual, Semi-auto or Auto mode. GitHub/Jira task intake reads remote tasks.

The initial supported stacks are React/Next.js and Java/Spring. PHP and Python projects are not supported. The result is a local release package: CycleCode does not deploy it, and Git push and pull requests stay your action.

## Get Started

1. [Install the application](INSTALL.md) from the official release assets. The desktop package includes its Java runtime. Install Git and the build tools your project needs (for example Node.js/npm, or a JDK with Maven) separately. If one is missing, CycleCode [tells you which one and where to get it](INSTALL.md#when-a-tool-or-git-is-missing).
2. Install an AI coding tool such as Claude Code and sign in with your own account. In the setup wizard, add and check that connection. One checked connection is enough: roles without their own connection use it. Advanced role settings and external MCP servers can wait.
3. From Home, choose **Create project**, enter a name and a short idea, then continue in Discovery. Aim first for a useful, saved product draft; implementation follows the applicable approval gates.

Follow the [first project walkthrough](GETTING-STARTED.md) for an example idea, the path to a checked Work Item, and help with common setup blockers. Provider accounts, CLI tools/authentication and project build tools depend on your choices. Model/API and other third-party charges are separate.

## Data, Updates And Terms

Project state and artifacts are stored locally. External AI providers can receive project context according to your configuration. [Data and backups](DATA-AND-PRIVACY.md) explains storage, backup contents and restore limits.

Updates are installed manually; unsigned builds are not installed automatically. [Upgrade instructions](INSTALL.md#updates) cover backups, update checks and supported profile upgrades.

The base edition is free for personal and commercial use under [LICENSE.txt](LICENSE.txt). Paid capabilities have separate terms; this README does not announce a paid feature list or promise future pricing. Read the [preview terms](PREVIEW-TERMS.txt) and [third-party notices](THIRD-PARTY-NOTICES.txt), with [license evidence](THIRD-PARTY-LICENSE-EVIDENCE.zip). Sharing official download links is welcome; republishing installers requires separate permission, subject to applicable law and third-party licenses.

## Engineering Notes

**Why did we reject this fix?** When switching coding agents, leave the next session a short decision record in the task. For example, if an order request times out:

- **Decision** — Retry reads automatically. Do not retry order creation.
- **Reason** — The server may have created the order before the response timed out. A second request could create a duplicate.
- **Revisit when** — The API supports idempotency keys and a test confirms that two attempts with the same key create exactly one order.

[From Jira to My Own AI Software Factory](https://vedacarrier.com/en/knowledge/ai-automation/from-jira-to-ai-software-factory?utm_source=github&utm_medium=referral&utm_campaign=vc-decision-en-github) explains which checks I moved from tickets and prompts into CycleCode.

### More engineering notes

- [Inside CycleCode 0.1.0-preview.7](https://vedacarrier.com/en/projects/cycle-code/inside-cyclecode-0-1-0-preview-7) — the JSON workflow engine, Semi-auto task preparation, and lessons from real agent failures.
- [Why AI Coding Agents Need Modular Architecture, Scope Rules, and Start Checks](https://vedacarrier.com/en/knowledge/software-engineering/modular-architecture-and-scope-for-ai-agents) — explicit module dependencies, coupled file scopes, and application-start checks.

## Feedback

[Report a bug or suggest an improvement](https://github.com/cyclecode-labs/releases/issues). Include your version, operating system, reproduction steps, and expected and actual behavior. Remove credentials and confidential project content from public screenshots and logs. License and redistribution questions can also be raised there.

Copyright © 2026 Rudenia Vitali. All rights reserved in proprietary components.
