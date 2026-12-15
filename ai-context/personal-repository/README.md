# Core personal context

This directory contains Raul Gomez's Core Personal AI-Context Package: seven modules of reusable instructions, preferences and personal knowledge, together with human-facing and AI-facing entry points and a complete license document. Its authoritative source is [ai-context-personal-core](https://github.com/Krul-dev/ai-context-personal-core); the separate [Personal AI-Context Package Index](https://github.com/Krul-dev/ai-context-personal) indexes personal packages.

## Contents

| Module | Purpose |
|---|---|
| [Communication](ai-context-modules/communication.md) | Language, clarity, terminology and presentation. |
| [Collaboration](ai-context-modules/collaboration.md) | Roles, autonomy, decision-making and repository assistant identity. |
| [Workflow](ai-context-modules/workflow.md) | Task organization, execution, validation and progress. |
| [Information management](ai-context-modules/information-management.md) | Reliability, status, consistency and traceability of information. |
| [Repository management](ai-context-modules/repository-management.md) | Documentation, version control, maintenance and change records. |
| [Context management](ai-context-modules/context-management.md) | Initialization, applicability, continuity and context maintenance. |
| [Personal identity](ai-context-modules/personal-identity.md) | Professional identification and attribution preferences. |

[LICENSE.md](LICENSE.md) contains the complete package license and accompanies independently distributed copies.

[AGENTS.md](AGENTS.md) is the AI-facing entry point for consulting and applying all seven modules. All relative paths in these entry points are resolved from this directory.

## Applicability and initialization

The modules apply according to their stated scope. Their maintenance location under `ai-context/personal-repository/` in the authoritative repository does not determine their scope elsewhere: they are intended for consumption as Personal-Global Context.

The working repository's root `AGENTS.md` must explicitly select this package for initialization and establish context precedence. The system's layers, in increasing precedence, are Personal-Global, Organization-Global, Organization-Repository and Personal-Repository Context. The package does not independently initialize other layers or replace the root entry point's rules.

The package defines the assistant's collaborative role but does not assign its name. Assign a name through the working environment configuration or designate one explicitly; otherwise, the assistant introduces itself by its role.

This package contains Raul Gomez's actual personal context. Its authoritative repository also serves as a public reference implementation of the AI Context Management Framework. Users developing their own Personal AI-Context Packages may study this implementation and adapt its contents to reflect their own knowledge, identity, preferences, principles and working practices. The package is not intended for arbitrary users: portability across working environments does not imply applicability across context owners.

## Manual provisioning

Copy the contents of this directory into the consuming repository's `ai-context/personal-global/` directory. Preserve `README.md`, `AGENTS.md`, `LICENSE.md` and the complete `ai-context-modules/` directory. Require consultation of `ai-context/personal-global/AGENTS.md` from the consuming repository's root `AGENTS.md`.

The package-relative paths work in either location. Provisioning is currently manual, and directory conventions remain provisional pending formal technical specifications. Changes to a provisioned copy do not update the authoritative source; propose core personal context changes there for the owner's approval.

When sharing the package, retain the attribution to Raul Gomez, the copyright notice, the license notice and warranty disclaimer, and the link to the authoritative source where reasonably practicable. Indicate any modifications and retain indications of previous modifications. Include the license text or a link to it, and do not impose restrictions that prevent recipients from exercising the licensed rights. These instructions summarize the redistribution requirements; see [LICENSE.md](LICENSE.md) for the complete terms.

## Authorship and license

Developed and maintained by [Raul Gomez](https://github.com/Krul-dev/).

Copyright © 2026 Raul Gomez.

The contents of this package are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

See [LICENSE.md](LICENSE.md) for the complete terms.
