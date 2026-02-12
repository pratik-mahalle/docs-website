# Contributing to Infraudit

Thank you for your interest in contributing to Infraudit! This guide will help you get started.

## Code of Conduct

We are committed to providing a welcoming and inclusive environment. Please be respectful and professional in all interactions.

## Ways to Contribute

### Reporting Bugs

If you find a bug, please open an issue on GitHub with:

1. A clear description of the issue
2. Steps to reproduce the problem
3. Expected vs actual behavior
4. Your environment (OS, Python version, Infraudit version)
5. Any relevant logs or error messages

### Suggesting Features

We welcome feature suggestions! Please open an issue with:

1. A clear description of the feature
2. Use cases and benefits
3. Any relevant examples or mockups

### Contributing Code

#### Getting Started

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/infraudit.git
   cd infraudit
   ```

3. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

4. Install dependencies:
   ```bash
   pip install -e ".[dev]"
   ```

#### Development Workflow

1. Create a new branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. Make your changes
3. Run tests:
   ```bash
   pytest
   ```

4. Run linters:
   ```bash
   flake8 infraudit/
   black infraudit/
   mypy infraudit/
   ```

5. Commit your changes:
   ```bash
   git commit -m "Add feature: description"
   ```

6. Push to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```

7. Open a Pull Request

#### Pull Request Guidelines

- Keep PRs focused on a single issue or feature
- Include tests for new functionality
- Update documentation as needed
- Follow the existing code style
- Write clear commit messages
- Link to related issues

### Writing Documentation

Documentation improvements are always welcome! You can:

- Fix typos or clarify existing docs
- Add examples or tutorials
- Improve API documentation
- Translate documentation

To contribute to documentation:

1. Documentation source is in the `docs/` directory
2. We use MkDocs for documentation
3. Preview your changes:
   ```bash
   mkdocs serve
   ```
4. Follow the same PR process as code contributions

### Adding Policies

To add a new security policy:

1. Create a new policy file in `policies/`:
   ```yaml
   id: my-custom-policy
   name: My Custom Policy
   description: Description of what this policy checks
   severity: HIGH
   
   rules:
     - resource_type: aws_s3_bucket
       conditions:
         - property: versioning
           operator: equals
           value: true
   ```

2. Add tests for your policy
3. Update documentation
4. Submit a PR

## Development Setup

### Project Structure

```
infraudit/
├── infraudit/           # Main package
│   ├── scanners/       # Scanner implementations
│   ├── policies/       # Policy engine
│   ├── providers/      # Cloud provider integrations
│   └── reports/        # Reporting functionality
├── tests/              # Test suite
├── docs/               # Documentation
├── policies/           # Default policies
└── examples/           # Example scripts
```

### Running Tests

```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_scanners.py

# Run with coverage
pytest --cov=infraudit

# Run specific test
pytest tests/test_scanners.py::test_aws_scanner
```

### Code Style

We follow PEP 8 with some modifications:

- Line length: 100 characters
- Use Black for formatting
- Use type hints where possible
- Write docstrings for public functions

Format your code:
```bash
black infraudit/
isort infraudit/
```

### Type Checking

We use mypy for type checking:

```bash
mypy infraudit/
```

## Testing Guidelines

### Writing Tests

- Use pytest for all tests
- Aim for high test coverage
- Use mocking for external services
- Include both unit and integration tests

Example test:

```python
import pytest
from infraudit.scanners import S3Scanner

def test_s3_scanner():
    scanner = S3Scanner()
    results = scanner.scan(bucket_name='test-bucket')
    
    assert results is not None
    assert len(results) > 0

@pytest.mark.integration
def test_s3_scanner_integration():
    # Integration test with real AWS
    pass
```

### Test Organization

- `tests/unit/`: Unit tests
- `tests/integration/`: Integration tests
- `tests/fixtures/`: Test fixtures and data

## Release Process

1. Update version in `setup.py`
2. Update CHANGELOG.md
3. Create release branch: `git checkout -b release/v1.0.0`
4. Run full test suite
5. Create tag: `git tag v1.0.0`
6. Push tag: `git push origin v1.0.0`
7. Create GitHub release

## Community

- GitHub Discussions: Ask questions and share ideas
- Issue Tracker: Report bugs and request features
- Slack: Join our community chat (link in README)

## Recognition

Contributors are recognized in:
- CONTRIBUTORS.md file
- Release notes
- GitHub contributor graph

Thank you for contributing to Infraudit!
