# CI/CD Standards Summary

This document summarizes the CI/CD standards and requirements from the NHS Software Engineering Quality Framework, with links to the detailed source materials.

## Core CI/CD Principles

### 1. Continuous Integration Fundamentals

Source: [practices/continuous-integration.md](practices/continuous-integration.md)

**Key Requirements:**

- **Fast Builds**: Build pipelines should complete in under 10 minutes
  - Use parallelization and caching (Maven, Docker, etc.)
  - See [fast feedback pattern](patterns/fast-feedback.md)

- **Everything as Code**: All pipelines must be written as code
  - Version controlled
  - Code-reviewed
  - Testable

- **Deploy What You Tested**: Never rebuild deployment artifacts for final release
  - Create immutable, signed artifacts after testing
  - Use the same artifact across all environments

- **Avoid Collisions**: Changes must be independent of concurrent changes
  - Any release can be taken at any time
  - Frequent merges to prevent integration issues

- **Address Failures Immediately**:
  - False/intermittent failures destroy confidence
  - Build failures must be clear and concise
  - Use chat notifications over emails

- **Run Pipelines Regularly**:
  - Even without code changes, dependencies/infrastructure may have changed
  - Stay up to date and discover issues early

### 2. Quality Gates Automation

Source: [practices/continuous-integration.md](practices/continuous-integration.md), [quality-checks.md](quality-checks.md)

**All quality checks must be automated in CI/CD pipelines:**

#### Functionality Checks
- **Unit tests** (Universal) - Must fail build if any test fails
- **Integration tests** (Universal) - Must fail build if any test fails
- **API/Contract tests** (Contextual) - Must fail build if any test fails
- **UI tests** (Contextual) - Must fail build if any test fails

#### Security Checks
- **Secret scanning** (Universal) - Block commits and server-side scanning
  - Tool: [nhsd-git-secrets](tools/nhsd-git-secrets/README.md)
- **Security code analysis** (Universal) - Must use SonarQube default gateways
  - Tool: [SonarQube](tools/sonarqube.md) (Developer Edition or higher for OWASP)
- **Dependency scanning** (Universal) - Must fail on High severity CVEs
  - Tool: [dependency-check-maven](tools/dependency-check-maven/README.md)
- **Security testing** (Contextual) - Runtime security testing

#### Maintainability Checks
- **Code coverage** (Universal) - Must meet SonarQube default gateways
  - New code must meet default coverage
  - Legacy code can start lower with improvement plan
- **Code smells** (Universal) - Must use SonarQube default rules/gateways
- **Duplicate code scan** (Universal) - Must use SonarQube default gateways
- **Dead code detection** (Universal)

#### Resilience Checks (Contextual)
- **Performance tests** - Must score and fail if not meeting acceptable level
  - See [performance testing practices](practices/performance-testing.md)
- **Load tests** - Understand behavior under expected load
- **Stress tests** - Near-maximum capacity testing
- **Soak tests** - Sustained heavy load testing
- **Capacity tests** - Identify breaking point
- **Chaos tests** - Regular game days (at least every couple of months)
  - Tool: [aws-fis](tools/aws-fis/README.md)

#### Other Checks
- **Code review** (Universal) - Must be enforced and audited in workflow
- **Accessibility tests** (Contextual) - For applications with UI
- **Tech radar check** (Universal) - Ensure tools align with organizational standards

**RAG Rating System:**
- **Green** = Automated via CI/CD, acts as quality gate, tolerances agreed
- **Amber** = Applied but not consistently/fully automated
- **Red** = Not applied
- **N/A** = Not applicable

### 3. IDE Integration for Fast Feedback

Source: [practices/continuous-integration.md](practices/continuous-integration.md)

**Requirements:**
- Code linting, static analysis, unit testing, security scanning should trigger locally via git hooks
- Provides instant feedback without waiting for pipeline
- Tools should integrate directly into IDE (SonarQube, JaCoCo, etc.)

## Deployment Standards

### 4. Deployment Strategy

Source: [patterns/deployment.md](patterns/deployment.md)

**Key Requirements:**

#### Immutable Signed Artifacts
- After merge and all tests pass, create deployment artifact
- Must be:
  - Immutable
  - Tagged
  - Signed
  - Stored accessibly (GitHub, S3)
- Same artifact used across all environments

#### Path to Live Environments
Typical environments:
1. Dev environments
2. Integration test environments
3. User Acceptance Test environments
4. Non-functional/pre-production/live-like environment
5. Production environment

**Important:**
- No lower environment should have access to higher environments
- Use **pull model** from higher environments (not push from lower)
- Pre-production environment must test deployment process
- Restrict permissions using separate roles

#### Zero-Downtime Deployments
- **Must** achieve zero downtime deployments
- If not possible, document via [Any Decision Record](any-decision-record-template.md)
- Use **Blue-Green deployment** strategy:
  - Maintain two identical production environments
  - Deploy to idle environment
  - Run smoke tests
  - Switch traffic
  - Soak period to validate
  - Rapid rollback available if issues arise

#### Rollback Strategy
- Must have mechanism to revert failed deployments quickly
- Test rollback mechanism regularly
- If no rollback possible, flag as "High Risk" deployment
- Consider frequent, smaller changes to reduce risk

#### Continuous Deployment vs Continuous Delivery
- **Target**: Continuous deployment (automatic to production)
- **Reality**: May need approval gateways for clinical/security/service requirements
- Implement approval gateways in CD pipeline
- Aspire to [Governance as a side effect](patterns/governance-side-effect.md)
- Migrate toward more frequent, smaller deployments

#### Manual Deployments
- Should be **avoided**
- If required:
  - Minimize access rights needed
  - User should not need full admin rights
  - Example: Write to SSM parameter, trigger automated pipeline via EventBridge

### 5. Example Deployment Pipeline

Source: [patterns/deployment.md](patterns/deployment.md)

**22-step deployment process** including:
1. Developer commits to branch
2. Tests run on branch
3. Peer review
4. Merge to main
5. All tests run (linting, security, code quality, accessibility)
6. Artifacts built
7. Deploy to preprod environment
8. Blue-green deployment to preprod
9. Smoke tests
10. Switch traffic
11. Performance/soak tests
12. Monitoring
13. RFC approval check (if needed)
14. Deploy to production (first leg)
15. Smoke tests
16. Switch traffic
17. Monitoring and soak period
18. Deploy to second production leg
19. Final validation
20. Mark release successful

**Failure Mode**: At any stage, revert traffic to previously healthy leg and mark release as failed.

## GitHub Actions Specific Standards

### 6. GitHub Actions Security

Source: [practices/actions-best-practices.md](practices/actions-best-practices.md)

#### Secrets Management
- **Must** use GitHub Secrets (never hardcode)
- **Must not** use structured data as secrets (breaks redaction)
- Rotate secrets regularly
- Use environment-specific secrets
- **Must** enable secret scanner in workflows
- Public repos **must** enable GitHub Secret Scanner and Push Protection
- Never expose secrets in logs

#### Limiting Permissions
- **Must** use least privilege principle
- Explicitly define permissions in workflows:
  ```yaml
  permissions:
    contents: read
    pull-requests: write
  ```
- Use fine-grained tokens only if GitHub token cannot be used
- Use repository-scoped tokens (not organization-wide)

#### Third-Party Actions
- **Must** perform due diligence and code review before using
- **Must** pin actions to specific commit SHAs (not tags/branches):
  ```yaml
  # Best practice
  - uses: actions/checkout@2541b1294d2704b0964813337f33b291d3f8596b # v3.1.0
  ```
- Only use trusted actions from GitHub Marketplace
- Consider forking and maintaining critical actions
- Enable Dependabot alerts for GitHub Actions

#### Runner Security
- Self-hosted runners **must only** be used with private repositories
- If using self-hosted runners:
  - Run in isolated environments (containers/VMs)
  - Regularly update and patch
  - Implement network isolation
  - Use ephemeral runners when possible
- GitHub-hosted runners reset after each job (clean up sensitive data)

#### Pull Request Workflows
- Don't expose secrets to PR workflows from forks
- Use `pull_request_target` carefully with read-only permissions
- Enforce branch protection rules
- Require code reviews before merging

#### OIDC Integration (Recommended)
- **Prefer** OIDC over long-lived cloud credentials
- Example for AWS:
  ```yaml
  permissions:
    id-token: write
    contents: read
  steps:
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v1
      with:
        role-to-assume: arn:aws:iam::${{ secrets.AWS_ACCOUNT_ID }}:role/github-actions
        aws-region: eu-west-2
  ```
- Set specific subject claims in cloud provider
- Implement additional claim conditions (repository, branch, environment)

#### Audit and Monitoring
- Enable audit logging
- Set up alerts for suspicious activity
- Enforce code reviews for workflow file changes
- Use CODEOWNERS to restrict workflow modifications:
  ```
  .github/workflows/ @security-team
  ```
- Conduct regular security reviews

## AWS Specific Standards

### 7. AWS Infrastructure and Tooling

Source: [tools/acm-cert-monitor/README.md](tools/acm-cert-monitor/README.md), [tools/aws-fis/README.md](tools/aws-fis/README.md)

#### Infrastructure as Code
- Use Terraform for AWS infrastructure
- All infrastructure must be version controlled
- Infrastructure deployed through pipelines

#### Certificate Monitoring
- Implement automated ACM certificate monitoring
- Use Lambda + CloudWatch + SNS for notifications
- Alert at 45 days and 15 days before expiry
- Store webhook URLs in AWS Secrets Manager

#### Chaos Engineering
- Use AWS Fault Injection Simulator (FIS) for chaos tests
- Integrate with Jenkins/CI pipelines
- Regular game days (at least every couple of months)
- Test system self-healing, auto-scaling, and alerting

## Publishing Code Standards

### 8. Minimum Requirements for Public Code

Source: [quality-checks.md](quality-checks.md)

When publishing code to public repositories, the following **minimums** are required:

- **Unit tests**: GREEN
- **Integration tests**: AMBER (where applicable)
- **API/contract tests**: AMBER (where applicable)
- **UI tests**: AMBER (where applicable)
- **Secret scanning**: AMBER (including removal of any secrets)
- **Security code analysis OR Security testing**: AMBER (at least one)
- **Dependency scanning**: AMBER
- **Code coverage**: AMBER
- **Duplicate code scan**: AMBER
- **Code smells scan**: AMBER
- **Dead code scan**: AMBER
- **Code review**: GREEN
- **Accessibility tests**: AMBER (where applicable)

## Supporting Patterns

### 9. Related Patterns and Practices

- **[Automate Everything](patterns/automate-everything.md)** - Automation philosophy
- **[Little and Often](patterns/little-and-often.md)** - Incremental delivery
- **[Fast Feedback](patterns/fast-feedback.md)** - Quick build times
- **[Everything as Code](patterns/everything-as-code.md)** - Pipelines, infrastructure, configuration
- **[Governance as a Side Effect](patterns/governance-side-effect.md)** - Bake governance into process
- **[Testing Practices](practices/testing.md)** - Test pyramid, TDD, automation
- **[Security Practices](practices/security.md)** - Security throughout SDLC
- **[Securing Repositories](practices/securing-repositories.md)** - Repository security controls
- **[Service Reliability](practices/service-reliability.md)** - SRE practices
- **[Observability](practices/observability.md)** - Monitoring and logging

## Pipeline Healthcheck Questions

### 10. Self-Assessment Checklist

Source: [practices/continuous-integration.md](practices/continuous-integration.md)

Use these questions to assess your CI/CD maturity:

**Features:**
- Is your build pipeline fully automated?
- Is your infrastructure deployed through a pipeline?
- Is your pipeline written as code with unit tests?
- Can your pipeline build run locally?
- Do you run build steps in parallel?
- Do feature branch builds complete in under 10 minutes?
- Do you utilize IDE integrations for instant feedback?
- Do you have a full/overnight build?
- Are your builds reliable (low false failure rate)?
- Are build results clear and concise?

**Deployments:**
- Do you have a separate deployment pipeline?
- Are you deploying exactly what you tested?
- Is deployment fully automated?
- Is your rollout phased (blue/green, canary)?

**Runtime Quality:**
- Do you have ongoing security vulnerability scanning?
- Do you regularly re-check against Tech Radar?

## Continuous Improvement

### 11. Review Cadence

Source: [quickstart.md](quickstart.md), [continuous-improvement.md](continuous-improvement.md)

**Required:**
- Run quality review every **3 months**
- Update engineering dashboards **monthly**
- Track progress using [insights/metrics.md](insights/metrics.md)
- Use [insights/review.md](insights/review.md) for team-led self-assessment

## Additional Resources

- **Full CI/CD Guidance**: [practices/continuous-integration.md](practices/continuous-integration.md)
- **Deployment Strategies**: [patterns/deployment.md](patterns/deployment.md)
- **GitHub Actions Security**: [practices/actions-best-practices.md](practices/actions-best-practices.md)
- **Quality Checks Index**: [quality-checks.md](quality-checks.md)
- **Engineering Principles**: [principles.md](principles.md)
- **Available Tools**: [tools/](tools/)

## Summary of Key Mandates

✅ **MUST DO:**
1. Pipelines complete in <10 minutes
2. All quality checks automated in CI/CD
3. Immutable, signed deployment artifacts
4. Zero-downtime blue-green deployments (or document exception)
5. Code review enforced in workflow
6. Secret scanning with blocks on commits
7. Dependency scanning failing on High severity CVEs
8. Pin GitHub Actions to commit SHAs
9. Use least privilege permissions
10. Regular game days for chaos testing (every 2 months)
11. Quality reviews every 3 months
12. Dashboards updated monthly

⚠️ **AVOID:**
1. Rebuilding artifacts for deployment
2. Manual deployments to production
3. Lower environments accessing higher environments
4. Hardcoded secrets
5. Using GitHub Actions tags/branches (use commit SHAs)
6. Self-hosted runners with public repos
7. Long-lived cloud credentials (use OIDC)
8. Ignoring build failures

---

**Document Version**: 1.0
**Last Updated**: 2025-11-04
**Framework Version**: See [git commit history](https://github.com/NHSDigital/software-engineering-quality-framework)
