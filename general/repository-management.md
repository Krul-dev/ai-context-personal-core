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
- Include a commit body when additional information is necessary to explain the motivation, nature or implications of the changes.
- Use the breaking change notation established by the specification when applicable.
- Maintain consistency in the interpretation and use of commit types throughout the repository.

## Change records

- Maintain a CHANGELOG file when the nature and evolution of the repository justify maintaining a human-readable record of significant changes.
- Prefer the conventions established by [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) unless more specific repository conventions have been established.
- Document significant changes according to their relevance to users and maintainers rather than reproducing the Git commit history.
- Record significant changes that have not yet been released under an `Unreleased` section.
- Organize changes using the applicable categories: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`.
- Associate published changes with their corresponding versions and release dates.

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
