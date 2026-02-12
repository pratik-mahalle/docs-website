# Configuration

This guide covers all configuration options available in Infraudit.

## Configuration File

Infraudit uses a YAML configuration file located at `~/.infraudit/config.yml` by default.

### Basic Configuration

```yaml
# Default provider settings
default_provider: aws
default_region: us-east-1

# Logging configuration
logging:
  level: INFO
  file: ~/.infraudit/logs/infraudit.log

# Output settings
output:
  format: json
  directory: ~/.infraudit/reports
```

## Provider Configuration

### AWS Configuration

```yaml
providers:
  aws:
    access_key_id: YOUR_ACCESS_KEY
    secret_access_key: YOUR_SECRET_KEY
    region: us-east-1
    assume_role_arn: arn:aws:iam::123456789012:role/InfrauditRole
    
    # Optional: Specify which services to scan
    services:
      - s3
      - ec2
      - iam
      - rds
      - lambda
```

### Azure Configuration

```yaml
providers:
  azure:
    subscription_id: YOUR_SUBSCRIPTION_ID
    client_id: YOUR_CLIENT_ID
    client_secret: YOUR_CLIENT_SECRET
    tenant_id: YOUR_TENANT_ID
    
    # Optional: Resource groups to scan
    resource_groups:
      - production
      - staging
```

### GCP Configuration

```yaml
providers:
  gcp:
    project_id: your-project-id
    credentials_file: /path/to/service-account.json
    
    # Optional: Specific regions to scan
    regions:
      - us-central1
      - us-east1
```

## Policy Configuration

### Enable/Disable Policies

```yaml
policies:
  # Enable all policies by default
  enabled: true
  
  # Disable specific policies
  disabled:
    - policy-id-1
    - policy-id-2
  
  # Set custom severity levels
  custom_severity:
    policy-id-3: CRITICAL
    policy-id-4: LOW
```

### Custom Policies

Create custom policies in `~/.infraudit/policies/`:

```yaml
# custom-s3-policy.yml
id: custom-s3-encryption
name: S3 Bucket Encryption
description: Ensures all S3 buckets have encryption enabled
severity: HIGH

rules:
  - resource_type: aws_s3_bucket
    conditions:
      - property: encryption
        operator: exists
        value: true
    
    remediation: |
      Enable encryption on the S3 bucket:
      aws s3api put-bucket-encryption --bucket BUCKET_NAME \
        --server-side-encryption-configuration \
        '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

## Compliance Configuration

Configure compliance frameworks:

```yaml
compliance:
  frameworks:
    - soc2
    - hipaa
  
  # Generate compliance reports
  reporting:
    enabled: true
    schedule: weekly
    recipients:
      - security@example.com
      - compliance@example.com
```

## Scanning Configuration

### Scan Settings

```yaml
scanning:
  # Parallel scanning
  parallel: true
  workers: 4
  
  # Rate limiting
  rate_limit:
    requests_per_second: 10
  
  # Timeout settings
  timeout:
    connection: 30
    read: 60
  
  # Retry settings
  retry:
    max_attempts: 3
    backoff: exponential
```

### Resource Filtering

```yaml
filters:
  # Include only specific resources
  include:
    tags:
      environment: production
      team: platform
  
  # Exclude specific resources
  exclude:
    names:
      - test-*
      - dev-*
    ids:
      - resource-id-1
```

## Notification Configuration

### Email Notifications

```yaml
notifications:
  email:
    enabled: true
    smtp_host: smtp.example.com
    smtp_port: 587
    username: notifications@example.com
    password: YOUR_PASSWORD
    from: infraudit@example.com
    
    # Send notifications for specific severities
    severities:
      - CRITICAL
      - HIGH
```

### Slack Integration

```yaml
notifications:
  slack:
    enabled: true
    webhook_url: https://hooks.slack.com/services/YOUR/WEBHOOK/URL
    channel: "#security-alerts"
    
    # Customize message format
    message_template: |
      :warning: Infraudit Alert
      Severity: {severity}
      Resource: {resource}
      Issue: {finding}
```

## Advanced Configuration

### Custom Scripts

Run custom scripts before/after scans:

```yaml
hooks:
  pre_scan:
    - /path/to/pre-scan-script.sh
  
  post_scan:
    - /path/to/post-scan-script.sh
  
  on_critical_finding:
    - /path/to/alert-script.sh
```

### API Configuration

```yaml
api:
  enabled: true
  host: 0.0.0.0
  port: 8080
  
  # API authentication
  auth:
    type: token
    token: YOUR_API_TOKEN
```

## Environment Variables

You can override configuration using environment variables:

```bash
export INFRAUDIT_AWS_ACCESS_KEY_ID=your-key
export INFRAUDIT_AWS_SECRET_ACCESS_KEY=your-secret
export INFRAUDIT_LOG_LEVEL=DEBUG
export INFRAUDIT_OUTPUT_FORMAT=json
```

## Configuration Precedence

Configuration is loaded in this order (later overrides earlier):

1. Default configuration
2. Configuration file (`~/.infraudit/config.yml`)
3. Environment variables
4. Command-line arguments
