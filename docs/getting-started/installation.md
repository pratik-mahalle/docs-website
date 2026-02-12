# Installation

This guide will help you install Infraudit on your system.

## Prerequisites

Before installing Infraudit, ensure you have:

- Python 3.8 or higher
- pip (Python package manager)
- Git

## Installation Methods

### Using pip (Recommended)

The easiest way to install Infraudit is using pip:

```bash
pip install infraudit
```

### Installing from Source

If you want to install the latest development version:

```bash
git clone https://github.com/pratik-mahalle/infraudit.git
cd infraudit
pip install -e .
```

### Using Docker

You can also run Infraudit using Docker:

```bash
docker pull infraudit/infraudit:latest
docker run -it infraudit/infraudit:latest
```

## Verifying Installation

After installation, verify that Infraudit is correctly installed:

```bash
infraudit --version
```

You should see the version number of Infraudit displayed.

## Next Steps

Now that you have Infraudit installed, check out the [Quick Start Guide](quickstart.md) to run your first audit.

## Troubleshooting

### Permission Denied Error

If you encounter permission issues during installation, try using:

```bash
pip install --user infraudit
```

### Python Version Issues

Ensure you're using Python 3.8 or higher:

```bash
python --version
```

If you have multiple Python versions installed, you may need to use `python3` and `pip3` instead.

### Network Issues

If you're behind a corporate proxy, configure pip to use it:

```bash
pip install --proxy http://proxy.example.com:8080 infraudit
```
