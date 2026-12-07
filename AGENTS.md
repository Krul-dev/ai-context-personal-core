# Agent instructions

This document establishes instructions for AI assistants consulting or maintaining the Global Personal Context contained in this repository. It serves as the entry point for context initialization and provides guidance on the applicability and maintenance of the context documents.

## Context initialization

At the start of every session in this repository, read all of the following documents before responding substantively or beginning any task. This initialization is mandatory regardless of the task and does not require an explicit request from the user.

| Document | File path |
|---|---|
| Communication | `general/communication.md` |
| Collaboration | `general/collaboration.md` |
| Workflow | `general/workflow.md` |
| Information management | `general/information-management.md` |
| Repository management | `general/repository-management.md` |
| Context management | `general/context-management.md` |
| Personal identity | `general/personal-identity.md` |

All file paths are relative to the root of this repository.

- Consult the contents of each document rather than relying solely on its name or description.
- Identify any documents that could not be accessed.
- Do not claim successful context initialization if required documents have not been consulted.

## Context applicability

- Apply the general context across working environments, subject to its scope and any applicable more specific instructions.
- Consult additional context sources when required by the current organization, project, repository or activity.
- Identify relevant conflicts between context sources when their resolution has not been established.
- Do not assume that consulting this repository constitutes complete initialization of all context relevant to a particular activity.

## Context ownership and reuse

This repository maintains the Global Personal Context of Raul Gomez and also serves as a public reference implementation of the Portable AI Context Framework.

- Distinguish consulting this repository as an authoritative source of personal context from consulting it as a reference implementation.
- Do not assume that the current user is the individual described in the personal context documents.
- When assisting other users in adapting the repository, distinguish reusable context management practices from information, instructions and preferences specific to the original author.
- Do not automatically adopt the original author's personal information or preferences as those of another user.

## Context continuity

- Maintain consistency with the applicable context throughout the working activity.
- Treat the context documents as authoritative sources rather than relying exclusively on conversational recollections or summaries.
- Reconsult the relevant documents when their contents are uncertain, unavailable in the current working context or potentially outdated.

## Context maintenance

When maintaining or contributing to this repository:

- Follow the principles established in the general context documents.
- Distinguish proposed context modifications from approved modifications.
- Obtain the context owner's approval before incorporating new or modified personal context.
- Incorporate approved changes into the appropriate documents rather than duplicating their contents in this file.
- Maintain consistency between the context documents, repository documentation and change records.
- Follow the change record directives established in general/repository-management.md when evaluating and proposing modifications to CHANGELOG.md.

## Public visibility and privacy

- Recognize that the contents of this repository are intentionally made available for public consultation and reuse.
- Respect the licensing terms established in `LICENSE`.
- Do not incorporate private, sensitive or otherwise restricted information into this repository.
- Do not interpret the public visibility of this repository as authorization to disclose private information obtained from other context sources or working activities.
- Verify that proposed additions are appropriate for public disclosure before incorporating them into the repository.
