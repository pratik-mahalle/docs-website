# Usage Guide

This guide provides detailed information on using Infraudit for various tasks.

## Basic Commands

### Audit Command

Run an infrastructure audit:

```bash
infraudit audit [OPTIONS]
```

#### Options

- `--provider PROVIDER`: Specify the cloud provider (aws, azure, gcp)
- `--region REGION`: Specify the region to scan
- `--resources RESOURCES`: Comma-separated list of resource types to scan
- `--output FILE`: Save results to a file
- `--format FORMAT`: Output format (json, html, pdf)
- `--compliance FRAMEWORK`: Check compliance with a specific framework
- `--verbose`: Enable verbose output

#### Examples

```bash
# Scan AWS infrastructure in us-east-1
infraudit audit --provider aws --region us-east-1

# Scan specific resources
infraudit audit --provider aws --resources s3,iam,ec2

# Generate SOC2 compliance report
infraudit audit --provider aws --compliance soc2 --format pdf

# Save results to JSON file
infraudit audit --provider aws --output report.json
```

### Configure Command

Configure provider credentials:

```bash
infraudit configure [PROVIDER]
```

#### Examples

```bash
# Configure AWS
infraudit configure aws

# Configure Azure with specific subscription
infraudit configure azure --subscription-id YOUR_SUB_ID

# Verify configuration
infraudit configure --verify
```

### Results Command

View and manage audit results:

```bash
infraudit results [OPTIONS]
```

#### Options

- `--list`: List all available reports
- `--show ID`: Show specific report by ID
- `--filter SEVERITY`: Filter by severity (critical, high, medium, low)
- `--export FILE`: Export results to file

#### Examples

```bash
# List all reports
infraudit results --list

# Show latest report
infraudit results

# Filter critical findings
infraudit results --filter critical

# Export to CSV
infraudit results --export findings.csv
```

### Policy Command

Manage security policies:

```bash
infraudit policy [ACTION] [OPTIONS]
```

#### Actions

- `list`: List all available policies
- `show ID`: Show policy details
- `enable ID`: Enable a policy
- `disable ID`: Disable a policy
- `validate FILE`: Validate a custom policy file

#### Examples

```bash
# List all policies
infraudit policy list

# Show policy details
infraudit policy show aws-s3-encryption

# Enable a policy
infraudit policy enable aws-iam-mfa

# Validate custom policy
infraudit policy validate my-custom-policy.yml
```

## Advanced Usage

### Scheduling Scans

Use cron to schedule regular scans:

```bash
# Daily scan at 2 AM
0 2 * * * infraudit audit --provider aws --output /var/log/infraudit/daily-$(date +\%Y\%m\%d).json
```

### Continuous Monitoring

Run Infraudit in daemon mode for continuous monitoring:

```bash
infraudit daemon start --interval 3600
```

This will run scans every hour and send alerts when new issues are found.

### CI/CD Integration

#### GitHub Actions Example

```yaml
name: Infrastructure Audit
on:
  push:
    branches: [main]
  schedule:
    - cron: '0 0 * * *'

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - name: Install Infraudit
        run: pip install infraudit
      
      - name: Run Audit
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        run: |
          infraudit audit --provider aws --output report.json
      
      - name: Upload Report
        uses: actions/upload-artifact@v2
        with:
          name: audit-report
          path: report.json
```

#### Jenkins Pipeline Example

```groovy
pipeline {
    agent any
    
    stages {
        stage('Infrastructure Audit') {
            steps {
                sh 'pip install infraudit'
                sh 'infraudit audit --provider aws --output report.json'
            }
        }
        
        stage('Check Results') {
            steps {
                script {
                    def report = readJSON file: 'report.json'
                    if (report.summary.critical > 0) {
                        error("Critical security issues found!")
                    }
                }
            }
        }
    }
    
    post {
        always {
            archiveArtifacts artifacts: 'report.json'
        }
    }
}
```

### API Usage

Use the Infraudit API programmatically:

#### Python Example

```python
from infraudit import InfrauditClient

# Initialize client
client = InfrauditClient(
    provider='aws',
    access_key='YOUR_KEY',
    secret_key='YOUR_SECRET'
)

# Run audit
results = client.audit(
    region='us-east-1',
    resources=['s3', 'iam']
)

# Process results
for finding in results.findings:
    if finding.severity == 'CRITICAL':
        print(f"Critical issue: {finding.message}")
        # Take action, send alert, etc.
```

#### REST API Example

```bash
# Start API server
infraudit api start

# Trigger audit via API
curl -X POST http://localhost:8080/api/v1/audit \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "aws",
    "region": "us-east-1",
    "resources": ["s3", "iam"]
  }'

# Get results
curl http://localhost:8080/api/v1/results/latest \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Remediation

Some issues can be automatically remediated:

```bash
# Show remediable issues
infraudit remediate --list

# Apply automatic remediation
infraudit remediate --apply --finding-id FINDING_ID

# Dry run (show what would be changed)
infraudit remediate --apply --dry-run
```

## Best Practices

### 1. Regular Scanning

- Run daily scans on production environments
- Run scans after infrastructure changes
- Set up continuous monitoring for critical resources

### 2. Policy Management

- Review and update policies regularly
- Create custom policies for your organization's needs
- Disable irrelevant policies to reduce noise

### 3. Prioritization

- Focus on critical and high-severity findings first
- Use compliance frameworks to guide priorities
- Track metrics over time to measure improvement

### 4. Integration

- Integrate with your ticketing system
- Set up automated alerts for critical findings
- Include audits in your CI/CD pipeline

### 5. Documentation

- Document your remediation procedures
- Keep track of exceptions and waivers
- Maintain an audit trail of changes

## Troubleshooting

### Common Issues

#### Authentication Errors

```bash
# Verify credentials
infraudit configure --verify

# Check credential permissions
infraudit test-permissions --provider aws
```

#### Timeout Errors

```bash
# Increase timeout
infraudit audit --timeout 300

# Scan smaller regions/resources at a time
infraudit audit --region us-east-1 --resources s3
```

#### Rate Limiting

```bash
# Reduce concurrent requests
infraudit audit --workers 2 --rate-limit 5
```

## Getting Help

```bash
# Show help for any command
infraudit --help
infraudit audit --help

# Show version
infraudit --version

# Enable debug logging
infraudit audit --log-level DEBUG
```
