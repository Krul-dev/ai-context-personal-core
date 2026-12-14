# Repository agent instructions

This document governs AI entities working within the authoritative Core Personal AI-Context Package repository of Raul Gomez. It establishes repository initialization, precedence and maintenance responsibilities within the AI Context Management System maintained by StatHub.

## Context initialization

At the start of every session, before responding substantively or beginning any task:

1. Read [ai-context/personal-repository/AGENTS.md](ai-context/personal-repository/AGENTS.md).
2. Follow that entry point to read all seven required core personal context modules and apply its initialization and reporting instructions.
3. Consult any additional context required by the current activity. Identify unavailable sources and unresolved conflicts.

Paths in this file are relative to this repository's root. Module paths in the nested entry point are relative to that entry point's containing directory. Delegation is mandatory regardless of the task; reading this root file alone does not complete initialization.

## Context applicability and precedence

The context layers, in increasing order of precedence, are:

1. Personal-Global Context.
2. Organization-Global Context.
3. Organization-Repository Context.
4. Personal-Repository Context.

This repository initializes its local personal context through `ai-context/personal-repository/AGENTS.md`. No other layer directories or initialization sources are currently declared here. Consult additional sources when the activity requires them; do not assume that initializing this package initializes all relevant context.

Apply instructions according to their scope and the layer precedence above. This root entry point governs repository-specific initialization and maintenance. Identify relevant conflicts whose resolution is not established rather than silently choosing an interpretation.

The modules' development location does not restrict their applicability. They are intended to be provisioned as Personal-Global Context in other repositories. Each consuming repository's root `AGENTS.md` must explicitly establish its own initialization and precedence rules; this root file is not the portable package entry point. Directory conventions remain provisional pending formal technical specifications.

## Context ownership and continuity

- Treat this repository as the authoritative source of the core personal package, distinct from the [Personal AI-Context Package Index](https://github.com/Krul-dev/ai-context-personal).
- The working environment configuration is responsible for selecting the appropriate Personal AI-Context Package. Once this package is explicitly selected, apply its personal context according to its declared scope, including the user identity established in the personal identity module.
- Maintain consistency with applicable context throughout the activity. Reconsult authoritative documents when their contents are uncertain, unavailable or potentially outdated.

## Context maintenance

- Follow the initialized modules when maintaining this repository.
- Distinguish proposed changes from approved changes. Obtain the context owner's approval before incorporating new or modified personal context.
- Incorporate approved changes into the appropriate modules rather than duplicating their contents in entry points.
- Preserve consistency between modules, entry points, documentation and change records.
- Follow [ai-context/personal-repository/ai-context-modules/repository-management.md](ai-context/personal-repository/ai-context-modules/repository-management.md) for commit proposals and CHANGELOG recommendations. Obtain explicit approval before modifying `CHANGELOG.md`.
- Preserve authorship, licensing and development history.
- Keep authoritative-repository maintenance instructions separate from the portable instructions for consuming the package's intellectual knowledge.

## Public visibility and privacy

- Respect the [LICENSE.md](LICENSE.md) and the intentionally public nature of this repository.
- Do not incorporate private, sensitive or restricted information. Verify that additions are appropriate for public disclosure.
- Public visibility does not authorize disclosure of private information obtained from other context sources or activities.
