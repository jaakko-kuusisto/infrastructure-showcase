# Development Infrastructure and Automation

A self-hosted software engineering environment
supporting compiler development, application frameworks,
simulation research and automated quality assurance.

Designed and operated as part of my independent
software engineering projects.

## Infrastructure

- Arch Linux development environment.
- Self-hosted Linux CI runners.
- Dedicated build and verification workflows.
- GCC and Clang compiler toolchains.
- CMake and Ninja build automation.
- Git and GitHub-based development coordination.

## Continuous integration

The infrastructure supports automated compilation,
unit and integration testing, architectural validation
and experimental research workloads.

Development changes are evaluated through pull
requests and automated verification before integration.

## Engineering quality

The development workflow emphasizes:

- Explicit architectural requirements.
- Automated dependency and interface validation.
- Reproducible compiler and application builds.
- Independent verification and review.
- Controlled integration of proposed changes.
- Transparent reporting of failed checks.

## AI-assisted development

AI-assisted engineering is used for implementation,
research, testing and documentation.

My responsibilities include technical direction,
architectural decisions, infrastructure administration,
resource management and evaluation of results.

Automated development is treated as an engineering
process requiring verification rather than unconditional
acceptance of generated code.

## Related projects

- [Dwarf C](https://github.com/jaakko-kuusisto/dwarfc-showcase)
- [Dwarf Engine](https://github.com/jaakko-kuusisto/engine-showcase)

## Evidence

See [Verification](verification.md) for observed
infrastructure and build results.

Internal credentials, network configuration and
private source repositories are not published.

## Development workflow

```mermaid
flowchart TD
    A[Technical direction] --> B[Development tasks]
    B --> C[Implementation]
    C --> D[Pull request]
    D --> E[Automated CI]
    D --> F[Engineering review]
    E --> G{Integration decision}
    F --> G
    G -->|Accepted| H[Protected branch]
    G -->|Changes required| C
```

Conceptual workflow; individual repositories may
use different integration policies.
