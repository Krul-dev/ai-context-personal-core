# Global Personal Context

This repository maintains a portable, version-controlled collection of personal context intended to support consistent collaboration with AI assistants across different working environments. It serves as an authoritative source of reusable personal instructions, preferences and knowledge, independently of particular organizations, projects, repositories or AI platforms.

The repository also serves as a public reference implementation of the Portable AI Context Framework, illustrating general principles and practices for the organization, use, maintenance and continuous improvement of persistent AI context.

## Objectives

- Establish consistent principles for collaboration with AI assistants.
- Maintain reusable personal context independently of particular working environments.
- Reduce the need to repeatedly communicate established instructions, preferences and knowledge.
- Facilitate continuity across working sessions and AI platforms.
- Support the incremental development and continuous improvement of personal context.
- Provide a practical reference for the development of similar personal context repositories.

## Context organization

Personal context is organized according to its scope and conditions of applicability.

General context establishes principles and preferences that apply across working environments unless superseded by more specific instructions, as well as personal information relevant across different activities.

Conditional context contains reusable instructions, preferences and knowledge whose applicability depends on the nature of the activity or working environment.

The initial version of this repository focuses on general context. Conditional context will be incorporated as relevant requirements emerge.

## Repository structure

| File or directory | Description |
|---|---|
| `README.md` | Introduction to the repository and guidance on its use. |
| `AGENTS.md` | Instructions for AI assistants consulting this repository. |
| `CHANGELOG.md` | Record of significant changes to the repository and its context. |
| `LICENSE` | Licensing terms governing the use and distribution of the repository contents. |
| `general/` | Generally applicable personal context documents. |

The general context is organized into the following documents:

| Document | File path | Description |
|---|---|---|
| Communication | [`general/communication.md`](general/communication.md) | Language, terminology, clarity and presentation preferences. |
| Collaboration | [`general/collaboration.md`](general/collaboration.md) | Roles, responsibilities, autonomy and decision-making. |
| Workflow | [`general/workflow.md`](general/workflow.md) | Task organization, incremental execution, validation and progress management. |
| Information management | [`general/information-management.md`](general/information-management.md) | Information reliability, status, consistency and traceability. |
| Repository management | [`general/repository-management.md`](general/repository-management.md) | Repository organization, documentation, version control and maintenance. |
| Context management | [`general/context-management.md`](general/context-management.md) | Context initialization, applicability, continuity and continuous improvement. |
| Personal identity | [`general/personal-identity.md`](general/personal-identity.md) | Professional identification information and associated attribution preferences. |

All file paths are relative to the repository root.

## Using the context

To use the personal context in a working environment:

1. Make the relevant context documents accessible to the AI assistant.
2. Direct the assistant to consult `AGENTS.md` and the applicable context documents before undertaking substantive work.
3. Supplement the Global Personal Context with more specific context when required by the organization, project, repository or activity.
4. Reconsult the authoritative context documents when necessary to maintain consistency throughout the activity.

The mechanisms used to make context available may vary between AI platforms and working environments. This repository does not depend on a particular mechanism for context retrieval or initialization.

## Reusing the repository

The organization and contents of this repository may be used as a reference when developing other personal context repositories.

When adapting its contents, distinguish general practices for context management from instructions, preferences and information specific to the original author. Personal context should reflect the requirements and preferences of the individual it represents.

## Maintaining the context

The contents of this repository are intended to evolve through practical experience.

New instructions, preferences and knowledge may be identified during ordinary working activities. Proposed additions and refinements should be evaluated according to their scope, applicability and potential usefulness before being incorporated into the repository.

Approved changes should be incorporated into the appropriate context documents and maintained through version control. Significant changes should be documented in `CHANGELOG.md`.

The repository constitutes an authoritative source of Global Personal Context. Conversational summaries and platform-specific representations of this context should not be treated as substitutes for its authoritative documents.

## Public visibility and privacy

This repository is publicly accessible and contains personal context intentionally made available for public consultation and reuse.

Private, sensitive or otherwise restricted information should not be incorporated into this repository. Such information should be maintained separately in appropriately restricted working environments.

The public visibility of this repository does not imply authorization to disclose private information obtained from other context sources or working activities.

## Authorship

This repository is developed and maintained by [Raul Gomez](https://github.com/Krul-dev/).

## License

The contents of this repository are distributed under the MIT License.

Copyright (c) 2026 Raul Gomez.

See the [LICENSE](LICENSE) file for the complete licensing terms.
