# API Reference

This document provides comprehensive information about the Infraudit API.

## REST API

The Infraudit REST API allows you to integrate infrastructure auditing into your applications and workflows.

### Base URL

```
http://localhost:8080/api/v1
```

### Authentication

All API requests require authentication using Bearer tokens:

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  http://localhost:8080/api/v1/audit
```

### Endpoints

#### Start Audit

Start a new infrastructure audit.

**Request:**
```http
POST /api/v1/audit
Content-Type: application/json
Authorization: Bearer YOUR_TOKEN

{
  "provider": "aws",
  "region": "us-east-1",
  "resources": ["s3", "iam", "ec2"],
  "compliance": "soc2"
}
```

**Response:**
```json
{
  "audit_id": "audit-12345",
  "status": "running",
  "started_at": "2026-02-12T20:00:00Z"
}
```

#### Get Audit Status

Check the status of a running audit.

**Request:**
```http
GET /api/v1/audit/{audit_id}
Authorization: Bearer YOUR_TOKEN
```

**Response:**
```json
{
  "audit_id": "audit-12345",
  "status": "completed",
  "started_at": "2026-02-12T20:00:00Z",
  "completed_at": "2026-02-12T20:05:00Z",
  "findings_count": 15
}
```

#### Get Results

Retrieve audit results.

**Request:**
```http
GET /api/v1/results/{audit_id}
Authorization: Bearer YOUR_TOKEN
```

**Response:**
```json
{
  "audit_id": "audit-12345",
  "summary": {
    "critical": 2,
    "high": 5,
    "medium": 6,
    "low": 2
  },
  "findings": [
    {
      "id": "finding-001",
      "severity": "CRITICAL",
      "resource_type": "aws_s3_bucket",
      "resource_id": "my-bucket",
      "policy": "s3-public-access",
      "message": "S3 bucket has public read access",
      "remediation": "Restrict bucket access to authorized users only"
    }
  ]
}
```

#### List Policies

Get all available policies.

**Request:**
```http
GET /api/v1/policies
Authorization: Bearer YOUR_TOKEN
```

**Response:**
```json
{
  "policies": [
    {
      "id": "aws-s3-encryption",
      "name": "S3 Bucket Encryption",
      "severity": "HIGH",
      "enabled": true
    }
  ]
}
```

## Python SDK

The Python SDK provides a convenient way to interact with Infraudit.

### Installation

```bash
pip install infraudit
```

### Basic Usage

```python
from infraudit import InfrauditClient

# Initialize client
client = InfrauditClient(
    provider='aws',
    access_key='YOUR_KEY',
    secret_key='YOUR_SECRET',
    region='us-east-1'
)

# Run audit
results = client.audit(resources=['s3', 'iam'])

# Process findings
for finding in results.findings:
    print(f"{finding.severity}: {finding.message}")
```

### API Reference

#### InfrauditClient

Main client class for interacting with Infraudit.

**Constructor:**
```python
InfrauditClient(
    provider: str,
    access_key: str = None,
    secret_key: str = None,
    region: str = None,
    config_file: str = None
)
```

**Methods:**

##### audit()

Run an infrastructure audit.

```python
results = client.audit(
    region: str = None,
    resources: List[str] = None,
    compliance: str = None
)
```

**Parameters:**
- `region`: AWS region to scan
- `resources`: List of resource types to scan
- `compliance`: Compliance framework (soc2, hipaa, etc.)

**Returns:** `AuditResults` object

##### get_policies()

Get available security policies.

```python
policies = client.get_policies(
    enabled_only: bool = True
)
```

**Returns:** List of `Policy` objects

##### configure()

Update client configuration.

```python
client.configure(
    access_key: str = None,
    secret_key: str = None,
    region: str = None
)
```

#### AuditResults

Represents audit results.

**Attributes:**
- `audit_id`: Unique audit identifier
- `summary`: Dictionary with finding counts by severity
- `findings`: List of `Finding` objects
- `completed_at`: Timestamp of completion

**Methods:**

```python
# Filter findings by severity
critical = results.filter(severity='CRITICAL')

# Get findings for specific resource
s3_findings = results.filter(resource_type='aws_s3_bucket')

# Export to JSON
results.to_json('report.json')

# Export to HTML
results.to_html('report.html')

# Export to PDF
results.to_pdf('report.pdf')
```

#### Finding

Represents a single finding.

**Attributes:**
- `id`: Unique finding identifier
- `severity`: Severity level (CRITICAL, HIGH, MEDIUM, LOW)
- `resource_type`: Type of resource
- `resource_id`: Resource identifier
- `policy`: Policy that was violated
- `message`: Description of the issue
- `remediation`: Steps to fix the issue

#### Policy

Represents a security policy.

**Attributes:**
- `id`: Unique policy identifier
- `name`: Human-readable name
- `description`: Policy description
- `severity`: Default severity level
- `enabled`: Whether the policy is enabled

## CLI Reference

### Global Options

```bash
infraudit [OPTIONS] COMMAND [ARGS]
```

**Options:**
- `--config FILE`: Configuration file path
- `--log-level LEVEL`: Logging level (DEBUG, INFO, WARNING, ERROR)
- `--version`: Show version
- `--help`: Show help

### Commands

#### audit

Run an infrastructure audit.

```bash
infraudit audit [OPTIONS]
```

**Options:**
- `--provider TEXT`: Cloud provider (aws, azure, gcp)
- `--region TEXT`: Region to scan
- `--resources TEXT`: Comma-separated resource types
- `--compliance TEXT`: Compliance framework
- `--output FILE`: Output file path
- `--format TEXT`: Output format (json, html, pdf)
- `--verbose`: Verbose output

#### configure

Configure provider credentials.

```bash
infraudit configure [PROVIDER] [OPTIONS]
```

**Options:**
- `--access-key TEXT`: Access key
- `--secret-key TEXT`: Secret key
- `--region TEXT`: Default region
- `--verify`: Verify configuration

#### results

View audit results.

```bash
infraudit results [OPTIONS]
```

**Options:**
- `--list`: List all reports
- `--show ID`: Show specific report
- `--filter TEXT`: Filter by severity
- `--export FILE`: Export results

#### policy

Manage policies.

```bash
infraudit policy [ACTION] [OPTIONS]
```

**Actions:**
- `list`: List policies
- `show ID`: Show policy details
- `enable ID`: Enable policy
- `disable ID`: Disable policy
- `validate FILE`: Validate custom policy

#### daemon

Run in daemon mode.

```bash
infraudit daemon [start|stop|status] [OPTIONS]
```

**Options:**
- `--interval SECONDS`: Scan interval
- `--pidfile FILE`: PID file location

## Data Models

### Audit Request

```json
{
  "provider": "aws",
  "region": "us-east-1",
  "resources": ["s3", "iam", "ec2"],
  "compliance": "soc2",
  "filters": {
    "tags": {
      "environment": "production"
    }
  }
}
```

### Audit Response

```json
{
  "audit_id": "audit-12345",
  "status": "completed",
  "started_at": "2026-02-12T20:00:00Z",
  "completed_at": "2026-02-12T20:05:00Z",
  "summary": {
    "critical": 2,
    "high": 5,
    "medium": 6,
    "low": 2,
    "total": 15
  },
  "findings": [...],
  "compliance_status": {
    "framework": "soc2",
    "passed": 45,
    "failed": 5,
    "compliance_score": 90
  }
}
```

### Finding Object

```json
{
  "id": "finding-001",
  "severity": "CRITICAL",
  "resource_type": "aws_s3_bucket",
  "resource_id": "my-bucket",
  "resource_name": "my-bucket",
  "policy": {
    "id": "s3-public-access",
    "name": "S3 Bucket Public Access"
  },
  "message": "S3 bucket has public read access",
  "description": "The S3 bucket is configured to allow public read access, which could expose sensitive data.",
  "remediation": "Restrict bucket access to authorized users only using bucket policies or ACLs.",
  "references": [
    "https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html"
  ],
  "detected_at": "2026-02-12T20:02:30Z"
}
```

## Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "AUTHENTICATION_FAILED",
    "message": "Invalid access credentials",
    "details": "The provided AWS access key is invalid"
  }
}
```

### Common Error Codes

- `AUTHENTICATION_FAILED`: Invalid credentials
- `PERMISSION_DENIED`: Insufficient permissions
- `RESOURCE_NOT_FOUND`: Resource does not exist
- `RATE_LIMIT_EXCEEDED`: Too many requests
- `INTERNAL_ERROR`: Server error

## Rate Limiting

API requests are rate limited to 100 requests per minute per token.

**Rate Limit Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1644710400
```

## Webhooks

Configure webhooks to receive notifications about audit events.

### Webhook Events

- `audit.started`: Audit has started
- `audit.completed`: Audit has completed
- `finding.critical`: Critical finding detected

### Webhook Payload

```json
{
  "event": "finding.critical",
  "timestamp": "2026-02-12T20:02:30Z",
  "data": {
    "audit_id": "audit-12345",
    "finding": {...}
  }
}
```
