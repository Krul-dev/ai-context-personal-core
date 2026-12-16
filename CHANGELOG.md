# Changelog

This document records significant changes to the Core Personal AI-Context Package, including additions, refinements and removals of context, as well as changes to its organization and usage procedures.

The format follows the conventions established by [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.2.2] - 2026-12-16

### Added

- Established a preference for Markdown over plain text
  for textual documentation, including licensing documents,
  unless technical requirements, external standards or
  compatibility constraints require another format.

## [0.2.1] - 2026-12-15

### Added

- Established that AI assistants do not claim authorship or add
  attribution to work products unless explicitly requested, while
  preserving any required disclosure of AI use.

### Changed

- Separated the repository assistant's collaborative role from its
  assigned name and underlying AI system. The package no longer
  supplies the name Calcifer: names are established by the working
  environment configuration or explicitly designated by the user, and
  unnamed assistants introduce themselves by role. To retain a name,
  assign it in the working environment configuration.

## [0.2.0] - 2026-12-14

### Added

- Defined portable package entry points in `ai-context/personal-repository/`:
  `README.md` for human-facing package documentation and `AGENTS.md` for
  AI-facing initialization and consultation of all seven context modules.

### Changed

- **Breaking change:** Replaced the MIT License with CC BY 4.0 as the
  sole current license for the repository and Core Personal AI-Context
  Package. This transition does not retroactively revoke permissions
  previously granted under the MIT License.
- Renamed the root license document to `LICENSE.md` and included an
  identical copy of the complete official license in the portable package.
- Updated documentation and manual provisioning instructions to preserve
  `README.md`, `AGENTS.md`, `LICENSE.md` and the complete
  `ai-context-modules/` directory, including attribution and licensing
  information. Consumers must update existing provisioning procedures.
- Established Raul Gomez as the default user of the selected personal
  context package, while distinguishing working identity from authentication.
- Assigned package selection to working environment configuration and
  removed instructions questioning the intended user's identity.
- Clarified the repository's role as both actual personal context and a
  public reference implementation of the AI Context Management Framework:
  portability across environments does not imply applicability across owners.
- Established `ai-context-personal-core` as the authoritative Core Personal
  AI-Context Package, distinct from the Personal AI-Context Package Index.
- **Breaking change:** Moved the seven modules from `general/` to
  `ai-context/personal-repository/ai-context-modules/` and delegated root
  initialization to the nested `AGENTS.md`. Update existing module paths.
  To consume the package as Personal-Global Context, copy the contents of
  `ai-context/personal-repository/` into `ai-context/personal-global/` and
  require its `AGENTS.md` from the consuming repository's root entry point,
  which must explicitly establish initialization and precedence rules.
- Documented manual provisioning and provisional directory conventions.
- Made context initialization, assistant introduction and initialization
  status reporting mandatory at the start of every repository session.
- Refined commit message conventions to establish descriptive commit bodies as the default.
- Established explicit relevance criteria and user approval requirements for CHANGELOG modifications.
- Established documentation requirements for breaking changes and consistency between commit messages, change records and versioning conventions.
- Standardized the presentation of commit proposals across working environments, including reference
  examples.

## [0.1.0] - 2026-11-29

### Added

- Initial repository structure and documentation.
- General context documents:
  - `general/communication.md`: communication preferences.
  - `general/collaboration.md`: collaborative principles, responsibilities and repository assistant identity.
  - `general/workflow.md`: task organization, incremental execution, validation and progress management.
  - `general/information-management.md`: information reliability, status, consistency and traceability.
  - `general/repository-management.md`: repository organization, documentation and maintenance principles.
  - `general/context-management.md`: context initialization, applicability, continuity and continuous improvement.
  - `general/personal-identity.md`: professional identification information and associated attribution preferences.
- `README.md` as the human-facing entry point to the repository.
- `AGENTS.md` as the AI-facing entry point for context initialization and maintenance.
- `CHANGELOG.md` to document the evolution of the Global Personal Context.
- Establishment of the repository as a public reference implementation of the Portable AI Context Framework.
- MIT License governing the use and distribution of the repository contents.
