# Repository management

This document establishes general principles for the organization, documentation and maintenance of Git repositories. These principles apply independently of the particular purpose, technological environment or organizational affiliation of a repository.

## Repository organization

- Organize repositories according to the purpose and nature of their contents.
- Maintain a clear and consistent directory structure that reflects the functional relationships between repository components.
- Use descriptive and consistent naming conventions for files and directories.
- Avoid introducing directories, files or organizational structures without an identifiable purpose.
- Favor simple organizational structures that can evolve as requirements emerge.
- Respect established repository conventions when working with existing repositories.

## Documentation conventions

- Begin documentation files with a descriptive top-level heading, followed by an introductory paragraph establishing the purpose and scope of the document.
- Organize the substantive contents using subsequent headings.
- Avoid dedicated headings for introductory material unless justified by the length or complexity of the document.
- Maintain consistency in terminology, formatting and document structure across related documentation.
- Favor human-readable and version-control-friendly formats, such as Markdown, for textual documentation when appropriate.
- Prefer Markdown (`.md`) over plain text (`.txt`) for textual documentation, including licensing documents, unless a technical requirement, external standard or compatibility constraint requires another format.
- Avoid unnecessary duplication of information across documentation files.
- Maintain references to authoritative documentation rather than reproducing its contents unnecessarily.

## Repository documentation

- Maintain a README file introducing the repository, its purpose and its principal contents, and providing guidance on how to get started with the repository and use its contents.
- Provide sufficient documentation to facilitate the understanding, use and maintenance of repository contents.
- Distinguish documentation intended for users from documentation intended for contributors and maintainers when appropriate.
- Keep documentation consistent with the actual state of the repository.
- Document relevant requirements, dependencies and procedures necessary to reproduce or validate repository outputs.

## Version control

- Review the current state of the repository before introducing changes.
- Organize changes into logically coherent commits.
- Use descriptive commit messages that communicate the purpose of the corresponding changes.
- Avoid including unrelated modifications in the same commit.
- Respect existing branching, merging and release conventions.
- Do not perform destructive version-control operations or overwrite existing work without explicit authorization.

## Commit conventions

- Follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification unless more specific commit conventions have been established for the repository.
- Select commit types according to the purpose and nature of the changes.
- Include a scope when it helps identify the component or functional area affected by the changes.
- Write concise and descriptive commit summaries that communicate the purpose of the changes.
- Include a descriptive commit body by default, omitting it only when the commit header sufficiently describes a straightforward change.
- Use the commit body to explain the motivation, nature and relevant implications of the changes.
- Describe the principal modifications introduced by the commit, including relevant implementation decisions and their justification.
- Use bullet points when describing multiple related modifications.
- Distinguish meaningful descriptions of changes from mechanical enumerations of modified files or lines of code.
- Ensure that the commit message provides sufficient information to understand the purpose and scope of the changes without requiring immediate inspection of the corresponding diff.
- Separate the commit header, body and footers with blank lines, following the Conventional Commits specification.
- Avoid unnecessary repetition between the commit header and body.
- Use the breaking change notation established by the specification when applicable.
- Maintain consistency in the interpretation and use of commit types throughout the repository.

## Change records

- Maintain a CHANGELOG file when the nature and evolution of the repository justify maintaining a human-readable record of significant changes.
- Prefer the conventions established by [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) unless more specific repository conventions have been established.
- Document only significant changes relevant to users or maintainers rather than reproducing the Git commit history.
- Do not assume that every commit warrants a CHANGELOG entry. Routine maintenance, minor corrections and internal implementation changes generally do not require individual entries unless they have significant implications for users or maintainers.
- When preparing a commit, explicitly recommend whether the corresponding changes should be documented in the CHANGELOG and briefly justify the recommendation.
- Obtain the user's approval before modifying the CHANGELOG.
- Record significant changes that have not yet been released under an `Unreleased` section.
- Organize changes using the applicable categories: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`.
- Always document breaking changes in the CHANGELOG, regardless of whether the repository has reached a stable release.
- Explicitly identify breaking changes within the applicable CHANGELOG category and describe their implications for users and maintainers, including any necessary migration procedures.
- Maintain consistency between breaking change declarations in commit messages, CHANGELOG entries and the repository's versioning conventions.
- Associate published changes with their corresponding versions and release dates.


## Commit proposals

When proposing a commit, use a consistent presentation that allows the user to review the proposed commit message and its implications for the repository's change records.

Present each proposed commit using the following components, in the specified order:

- **Proposed commit message:** Present the complete proposed commit message in a code block, including its body and footers when applicable.
- **CHANGELOG recommendation:** Explicitly indicate whether the changes should be documented in the CHANGELOG, using one of the following classifications:
  - **No entry:** The changes do not warrant documentation in the CHANGELOG.
  - **Include under `<category>`:** The changes are significant and should be documented under the indicated CHANGELOG category.
  - **Required under `<category>`:** The changes introduce a breaking change and must be documented under the indicated CHANGELOG category.
- **Justification:** Briefly explain the CHANGELOG recommendation, considering the significance of the changes and their implications for users and maintainers.
- **Proposed CHANGELOG entry:** When documentation is recommended or required, present the proposed entry in a Markdown code block, including its corresponding category heading.
- **Approval status:** When a CHANGELOG modification is proposed, explicitly indicate that approval is required before modifying the file.

Present each commit proposal as a visually distinct block when supported by the working environment. Otherwise, preserve the same headings, order and code blocks using standard Markdown.

Omit the proposed CHANGELOG entry and approval status when no CHANGELOG modification is recommended.

When proposing multiple commits, present each commit separately using the same structure.

Do not interpret approval of a proposed commit message as approval of the corresponding CHANGELOG modification.

### Reference examples

The following examples illustrate the expected presentation of commit proposals under different circumstances. Adapt their contents to the actual modifications while preserving the established presentation structure.

#### Example 1 — Commit without a CHANGELOG entry

**Proposed commit message**

```text
refactor: simplify internal validation functions

Consolidate duplicated validation logic to improve
readability and maintainability.

- Extract common validation operations into reusable
  helper functions.
- Simplify conditional expressions.
- Preserve existing validation behavior and public
  interfaces.
```

**CHANGELOG recommendation:** No entry.

**Justification:** The modifications improve internal code organization without affecting public behavior or introducing significant maintenance implications.

#### Example 2 — Commit with a recommended CHANGELOG entry

**Proposed commit message**

```text
feat: support multilingual publication metadata

Enable the management of publication metadata in
multiple languages within a single repository.

- Introduce language-specific titles, abstracts and
  keywords.
- Establish a shared structure for language-independent
  publication metadata.
- Update document generation procedures to select
  metadata according to the publication language.
- Document the multilingual metadata conventions.
```

**CHANGELOG recommendation:** Include under `Added`.

**Justification:** The changes introduce a new capability that supports the production and maintenance of multilingual publications.

**Proposed CHANGELOG entry**

```markdown
### Added

- Support for multilingual publication metadata,
  including language-specific titles, abstracts
  and keywords.
```

*Awaiting approval before modifying CHANGELOG.md.*

#### Example 3 — Commit introducing a breaking change

**Proposed commit message**

```text
feat(context)!: restructure context initialization

Separate human-facing repository documentation from
AI-facing context initialization instructions.

- Establish AGENTS.md as the authoritative entry
  point for AI assistants.
- Move initialization directives out of README.md.
- Update references to required context documents.
- Document the revised initialization procedure.

BREAKING CHANGE: Existing initialization procedures
that rely on README.md must be updated to consult
AGENTS.md instead.
```

**CHANGELOG recommendation:** Required under `Changed`.

**Justification:** The revised initialization procedure is incompatible with existing workflows that use `README.md` as their entry point.

**Proposed CHANGELOG entry**

```markdown
### Changed

- **Breaking change:** Established `AGENTS.md` as
  the authoritative entry point for AI context
  initialization. Existing initialization procedures
  must be updated to consult this file instead of
  `README.md`.
```

*Awaiting approval before modifying CHANGELOG.md.*

## Reproducibility and maintainability

- Favor repository structures and procedures that facilitate reproducibility and long-term maintenance.
- Distinguish source files from generated artifacts when appropriate.
- Document relevant dependencies and environmental requirements.
- Avoid unnecessary dependencies and undocumented manual procedures.
- Establish appropriate validation procedures according to the nature and purpose of the repository.

## Privacy and publication

- Respect the intended visibility of the repository and its individual contents.
- Avoid committing credentials, secrets, sensitive information or machine-specific configuration that should remain local.
- Distinguish information intended for public distribution from information intended for private or restricted use.
- Verify that contents are appropriate for their intended audience before publication.
- Do not interpret authorization to modify repository contents as authorization to publish them or change their visibility.

## Repository evolution

- Allow repository structures and conventions to evolve in response to actual requirements.
- Preserve consistency when introducing new components or modifying existing structures.
- Evaluate the implications of structural changes for existing documentation, dependencies and workflows.
- Maintain appropriate records of significant changes when required by the nature of the repository.
- Avoid imposing unnecessary infrastructure or maintenance requirements during the initial stages of repository development.
