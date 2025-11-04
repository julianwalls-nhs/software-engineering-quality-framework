# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the NHS Software Engineering Quality Framework - a documentation repository that defines "good" software engineering practices for NHS teams. It provides:

- Engineering principles based on Lean Software Development
- Patterns and practices for rapid, safe delivery
- Quality review tools and metrics
- Reusable tools and scripts for common engineering tasks
- Guidance on continuous improvement

The framework is intended to be public-facing and all content should be non-confidential.

## Repository Structure

```
├── principles.md           # Core 7 Lean principles (foundation document)
├── blueprints.md          # Index of blueprint solutions
├── patterns/              # Common patterns (e.g., automate-everything, little-and-often)
├── practices/             # Detailed practices (e.g., testing, security, CI/CD)
│   └── guides/           # Step-by-step guides (e.g., commit-purge, commit-signing)
├── insights/              # Quality review tools
│   ├── review.md         # Quality review process
│   └── metrics.md        # Engineering dashboard metrics
├── tools/                 # Reusable implementations
│   ├── nhsd-git-secrets/ # Git secrets scanning
│   ├── dependency-scan/  # Dependency vulnerability scanning
│   ├── aws-fis/          # AWS Fault Injection Simulator examples
│   └── sonarqube.md      # SonarQube configuration
├── quality-checks.md      # Index of all quality checks with RAG ratings
├── continuous-improvement.md  # How to practice continuous improvement
├── tech-debt.md          # Technical debt management
└── inclusive-language.md # Guidance on inclusive terminology
```

## Key Development Commands

### Linting

Check markdown formatting on changed files:
```bash
BRANCH_NAME=main scripts/markdown-check-format.sh
```

This runs markdownlint via Docker against all `.md` files that differ from the main branch. The script disables rules MD013 (line length) and MD033 (inline HTML).

### Git Hooks Setup

Configure pre-commit hook for markdown checking:
```bash
make config
```

This installs `scripts/markdown-check-format.sh` as a pre-commit hook.

### CI/CD

The repository uses GitHub Actions:
- `.github/workflows/markdown-check-format.yml` - Runs markdown linting on all PRs and pushes to main

## Content Guidelines

### When Editing Documentation

1. **Preview markdown** before committing to ensure formatting is correct
2. **Check spelling and grammar** - the framework aims for high quality
3. **Use inclusive language** - refer to `inclusive-language.md` for guidance on avoiding terms that cause hurt/offense
4. **Keep content public** - Nothing confidential, NHS-private, or containing personal data
5. **All links must be public** - Don't link to internal-only resources
6. **Reference issues in commits** - Use "Closes #123" format to auto-close issues

### Writing Style

- The framework is prescriptive but pragmatic
- Reference the NHS Service Standard using `[SERVICE-RELIABILITY](url)` format
- Reference NHS Digital Architecture Principles using `[ARCHITECTURE-SECURITY](url)` format
- Cross-reference other framework pages liberally to build a web of knowledge

### Quality Checks Structure

When adding or modifying quality checks in `quality-checks.md`:
- Classify as: Functionality, Security, Resilience, Maintainability, or Other
- Mark applicability: Universal or Contextual
- Define clear tolerances for "green" RAG status
- Suggest endorsed tools where applicable

### Tools Directory

When adding new tools to `tools/`:
- Include a comprehensive README.md
- Provide working implementations where possible, not just instructions
- Update `blueprints.md` with a link and classification (Full solution/Instructions, Recommended/Mandatory)
- Ensure tools are generic enough to be useful across NHS teams

## Architecture Principles

The framework advocates:

1. **User-led engineering** - Driven by user needs and service outcomes
2. **Team empowerment** - Delivery teams accountable for their products
3. **Active maintenance** - Products maintained for entire lifecycle
4. **Rapid iteration** - "Release early, release often"
5. **Automation-first** - Robust automation enforcing quality
6. **Cloud-native** - Loosely-coupled, serverless-preferred composable components
7. **Data-driven improvement** - Decisions based on metrics, not sentiment

## Cross-References

The framework complements:
- [NHS Service Standard](https://service-manual.nhs.uk/service-standard)
- [NHS Digital Architectural Principles](https://digital.nhs.uk/about-nhs-digital/our-work/nhs-digital-architecture/principles)
- [API Policies and Best Practice](https://digital.nhs.uk/developer/guides-and-documentation/api-policies-and-best-practice)

## Contributing Workflow

1. Create an issue first (check existing issues to avoid duplicates)
2. Create a branch (cannot push to main directly)
3. Make changes following the content guidelines above
4. Reference the issue in commits (e.g., "Closes #123")
5. Create a PR - framework owners are auto-assigned as reviewers
6. Address feedback and merge

## Common File Patterns

- `principles.md` - The foundational document, based on 7 Lean principles
- `patterns/*.md` - High-level patterns that span multiple practices
- `practices/*.md` - Specific technical practices with detailed guidance
- `*-decision-record-template.md` - Templates for documenting decisions
- `quality-checks.md` - Comprehensive index of all quality checks with RAG ratings

## Important Notes

- This is a **documentation repository only** - no application code
- Content is **public-facing** - assume the world can see it
- **Comments matter** - Even in open repos, they can be interpreted as official NHS communication
- The framework is **living** - continuous improvement applies to the framework itself
- Teams should conduct quality reviews **every 3 months** and update dashboards **monthly**
