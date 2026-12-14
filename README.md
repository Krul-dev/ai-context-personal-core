# Core Personal AI-Context Package

This repository, [ai-context-personal-core](https://github.com/Krul-dev/ai-context-personal-core), is the authoritative source of Raul Gomez's Core Personal AI-Context Package. Formerly named `ai-context-personal-global`, it is being developed within the AI Context Management System maintained by StatHub.

The package maintains reusable personal instructions, preferences and knowledge to support consistent collaboration with AI entities across working environments. The separate [Personal AI-Context Package Index](https://github.com/Krul-dev/ai-context-personal) serves as the index of personal AI-context packages; this repository maintains the authoritative core package contents.

## Repository structure

| File or directory | Purpose |
|---|---|
| [README.md](README.md) | Human-facing introduction to the authoritative repository. |
| [AGENTS.md](AGENTS.md) | Initialization, precedence and maintenance instructions for AI entities working in this repository. |
| [CHANGELOG.md](CHANGELOG.md) | Development history and significant changes. |
| [LICENSE.md](LICENSE.md) | Licensing terms. |
| [ai-context/personal-repository/](ai-context/personal-repository/README.md) | Core package, including human-facing and AI-facing entry points, its own `LICENSE.md` and seven context modules. |

## Context scope and precedence

The AI Context Management System distinguishes the following context layers in increasing order of precedence:

1. Personal-Global Context.
2. Organization-Global Context.
3. Organization-Repository Context.
4. Personal-Repository Context.

Each working repository's root `AGENTS.md` must explicitly establish its context initialization and precedence rules. The location where knowledge is developed does not determine its applicability: the modules maintained here under `ai-context/personal-repository/` are intended for consumption as Personal-Global Context in other working repositories.

The directory conventions are provisional until the AI Context Management technical specifications have been formalized. Only currently used context directories are present.

## Manual provisioning and use

1. Copy the contents of `ai-context/personal-repository/` into the consuming repository's `ai-context/personal-global/` directory, preserving `README.md`, `AGENTS.md`, `LICENSE.md` and the complete `ai-context-modules/` directory.
2. In the consuming repository's root `AGENTS.md`, explicitly require consultation of `ai-context/personal-global/AGENTS.md` before substantive work and establish the applicable context sources and precedence rules.
3. Follow the copied entry point to consult all seven modules. Supplement them with applicable organizational and repository context.
4. Reconsult the documents when needed for continuity and refresh provisioned copies manually when approved source changes are needed.

The nested entry points use package-relative paths and remain usable after copying. Copy the package contents, not this repository's root `AGENTS.md`, whose maintenance instructions are specific to the authoritative repository.

When sharing the package, retain the attribution to Raul Gomez, the copyright notice, the license notice and warranty disclaimer, and the link to the authoritative source where reasonably practicable. Indicate any modifications and retain indications of previous modifications. Include the license text or a link to it, and do not impose restrictions that prevent recipients from exercising the licensed rights. These instructions summarize the redistribution requirements; see [LICENSE.md](LICENSE.md) for the complete terms.

Provisioned copies consume the package's intellectual knowledge; they do not replace this repository as its authoritative source. Automated provisioning will be developed after the corresponding technical specifications have been established. No package manifests, dependency declarations or lockfiles are defined here.

## Maintenance and reuse

Maintain the core package in this repository and incorporate personal context changes only with the context owner's approval. Keep documentation, references and approved change records consistent. Follow the repository management module when proposing commits and CHANGELOG updates.

This repository contains Raul Gomez's actual personal context and serves as a public reference implementation of the AI Context Management Framework. It is not a generic personal context package for arbitrary users. Users developing their own Personal AI-Context Packages may study this implementation and adapt its contents to reflect their own knowledge, identity, preferences, principles and working practices. Portability across working environments does not imply applicability across context owners.

## Public visibility and privacy

The contents are intentionally public. Do not incorporate private, sensitive or restricted information. Public access does not authorize disclosure of private information obtained from other context sources or activities.

## Authorship

This repository is developed and maintained by [Raul Gomez](https://github.com/Krul-dev/).

## License

Copyright © 2026 Raul Gomez.

The contents of this repository are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

See [LICENSE.md](LICENSE.md) for the complete terms.
