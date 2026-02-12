# Overview

Infraudit is a powerful infrastructure auditing tool that helps you maintain security and compliance across your cloud and on-premises infrastructure.

## Architecture

Infraudit follows a modular architecture with these key components:

### Scanner Engine

The scanner engine is responsible for:
- Connecting to various infrastructure providers
- Collecting resource configurations
- Analyzing resources against security policies
- Generating findings and recommendations

### Policy Engine

The policy engine:
- Defines security and compliance rules
- Evaluates resources against policies
- Supports custom policy definitions
- Provides severity ratings for violations

### Reporting Engine

The reporting engine:
- Aggregates scan results
- Generates comprehensive reports
- Supports multiple output formats (JSON, HTML, PDF)
- Provides trend analysis and historical data

## Supported Providers

Infraudit supports the following infrastructure providers:

### Cloud Providers

- **AWS** (Amazon Web Services)
  - EC2, S3, IAM, RDS, Lambda, and more
- **Azure** (Microsoft Azure)
  - Virtual Machines, Storage, IAM, Databases
- **GCP** (Google Cloud Platform)
  - Compute Engine, Cloud Storage, IAM

### Container Platforms

- Kubernetes
- Docker
- Amazon ECS/EKS

### On-Premises

- VMware vSphere
- OpenStack

## Key Concepts

### Policies

Policies define the security and compliance rules that Infraudit uses to audit your infrastructure. Each policy includes:

- **Rule Definition**: What to check
- **Severity Level**: Critical, High, Medium, Low
- **Remediation Steps**: How to fix the issue

### Findings

Findings are issues discovered during an audit. Each finding includes:

- **Resource Details**: What resource is affected
- **Policy Violated**: Which policy was violated
- **Risk Level**: How serious the issue is
- **Recommendation**: How to fix it

### Compliance Frameworks

Infraudit supports various compliance frameworks:

- SOC 2
- HIPAA
- PCI-DSS
- ISO 27001
- CIS Benchmarks
- GDPR

## Workflow

A typical Infraudit workflow:

1. **Configuration**: Set up credentials and providers
2. **Scanning**: Run automated scans on your infrastructure
3. **Analysis**: Review findings and prioritize issues
4. **Remediation**: Fix identified issues
5. **Verification**: Re-scan to verify fixes
6. **Reporting**: Generate compliance reports

## FAQ

### How often should I run audits?

We recommend running audits:
- **Daily**: For production environments
- **Weekly**: For staging environments
- **On-demand**: Before deployments or compliance reviews

### Is my data secure?

Yes. Infraudit:
- Uses read-only access to your infrastructure
- Encrypts all credentials and sensitive data
- Does not store your infrastructure data
- Supports on-premises deployment

### Can I customize policies?

Absolutely! You can:
- Create custom policies using YAML
- Modify existing policies
- Import policies from the community
- Share policies with your team

### Does it support CI/CD integration?

Yes! Infraudit integrates with:
- GitHub Actions
- GitLab CI
- Jenkins
- CircleCI
- And more through our API

### What's the performance impact?

Infraudit:
- Uses read-only API calls
- Implements rate limiting
- Has minimal performance impact
- Runs scans in parallel when possible
