# Quick Start

This guide will help you run your first infrastructure audit with Infraudit.

## Your First Audit

### Step 1: Configure Credentials

Before running an audit, you need to configure your cloud provider credentials.

#### AWS Configuration

```bash
infraudit configure aws
```

This will prompt you for:
- AWS Access Key ID
- AWS Secret Access Key
- Default Region

#### Azure Configuration

```bash
infraudit configure azure
```

#### GCP Configuration

```bash
infraudit configure gcp
```

### Step 2: Run a Basic Audit

Run a simple audit on your infrastructure:

```bash
infraudit audit --provider aws
```

This will:
1. Connect to your AWS account
2. Scan your infrastructure
3. Generate a report of findings

### Step 3: View Results

View the audit results:

```bash
infraudit results
```

The results will show:
- Security vulnerabilities found
- Compliance issues
- Recommendations for remediation

## Example Output

```
Infraudit Audit Report
======================
Provider: AWS
Region: us-east-1
Scan Date: 2026-02-12

Summary:
- Critical Issues: 2
- High Priority: 5
- Medium Priority: 12
- Low Priority: 8

Critical Issues:
1. S3 bucket 'my-bucket' has public read access
2. IAM user 'admin' has excessive permissions

Recommendations:
- Restrict S3 bucket access to authorized users only
- Apply principle of least privilege to IAM users
```

## Common Use Cases

### Audit Specific Resources

Audit only specific resource types:

```bash
infraudit audit --provider aws --resources s3,iam
```

### Generate Compliance Report

Generate a compliance report for a specific framework:

```bash
infraudit audit --provider aws --compliance soc2
```

### Save Results to File

Save the audit results to a JSON file:

```bash
infraudit audit --provider aws --output report.json
```

## Next Steps

- Learn more about [configuration options](../guide/configuration.md)
- Explore the [User Guide](../guide/overview.md) for advanced features
- Check the [API Reference](../api/reference.md) for programmatic usage
