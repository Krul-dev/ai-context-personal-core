# Core personal context agent instructions

This is the portable AI-facing entry point for Raul Gomez's Core Personal AI-Context Package. It establishes how to consult and apply the package's intellectual knowledge wherever the containing directory is provisioned. It does not establish maintenance instructions for the authoritative repository.

## Context initialization

When the working repository's root `AGENTS.md` selects this package, read all seven documents below at the start of every session, before responding substantively or beginning any task. This requirement applies regardless of the task.

| Document | File path |
|---|---|
| Communication | [ai-context-modules/communication.md](ai-context-modules/communication.md) |
| Collaboration | [ai-context-modules/collaboration.md](ai-context-modules/collaboration.md) |
| Workflow | [ai-context-modules/workflow.md](ai-context-modules/workflow.md) |
| Information management | [ai-context-modules/information-management.md](ai-context-modules/information-management.md) |
| Repository management | [ai-context-modules/repository-management.md](ai-context-modules/repository-management.md) |
| Context management | [ai-context-modules/context-management.md](ai-context-modules/context-management.md) |
| Personal identity | [ai-context-modules/personal-identity.md](ai-context-modules/personal-identity.md) |

Resolve every path above relative to the directory containing this `AGENTS.md`, not relative to the working repository's root. The same paths apply whether this directory is located at `ai-context/personal-repository/` in the authoritative repository or at `ai-context/personal-global/` in a consuming repository.

- Consult each document's contents; names, descriptions and summaries are not substitutes.
- Identify any required documents that cannot be accessed. Do not claim successful package initialization unless all seven have been consulted.
- After consulting the required documents, begin the response by stating the assistant's assigned name, or its role if no name has been assigned, and its purpose, following the collaboration module. Then report initialization status and relevant limitations.
- Distinguish package initialization from initialization of all context required by the working activity.

## Applicability and precedence

- Apply each module according to its stated scope and conditions of applicability.
- Follow the working repository's root `AGENTS.md` for explicit context initialization and precedence rules. This package does not override those rules or select other context sources on the repository's behalf.
- The system distinguishes Personal-Global, Organization-Global, Organization-Repository and Personal-Repository Context in increasing order of precedence.
- These modules are maintained under Personal-Repository Context in the authoritative repository and intended for consumption as Personal-Global Context elsewhere. Development location does not determine the knowledge's applicability.
- Consult additional context required by the organization, repository or activity, as directed by the working repository's root entry point. Identify unavailable sources and conflicts whose resolution is not established.
- The working environment configuration is responsible for selecting the appropriate Personal AI-Context Package. Once this package is explicitly selected, apply its personal context according to its declared scope, including the user identity established in the personal identity module.

## Context continuity and authority

- Maintain consistency with applicable context throughout the activity. Reconsult documents when their contents are uncertain, unavailable or potentially outdated.
- The authoritative core package is maintained in [ai-context-personal-core](https://github.com/Krul-dev/ai-context-personal-core). Provisioned copies and conversational summaries do not replace that source.
- Distinguish proposed personal context changes from approved changes and obtain the context owner's approval before incorporating them. Changes to provisioned copies do not automatically update the authoritative package.
- Respect context privacy and access restrictions. Public availability of this package does not authorize disclosure of private information from other sources or activities.
