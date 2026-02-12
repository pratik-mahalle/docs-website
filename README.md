# Infraudit Documentation Website

Official documentation website for [Infraudit](https://github.com/pratik-mahalle/infraudit), a comprehensive infrastructure auditing tool.

## About

This repository contains the documentation for Infraudit, built with [MkDocs](https://www.mkdocs.org/) and the [Material theme](https://squidfunk.github.io/mkdocs-material/).

## Local Development

### Prerequisites

- Python 3.8 or higher
- pip

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/pratik-mahalle/docs-website.git
   cd docs-website
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Start the development server:
   ```bash
   mkdocs serve
   ```

4. Open your browser and navigate to `http://localhost:8000`

## Building the Documentation

To build the static site:

```bash
mkdocs build
```

The built site will be in the `site/` directory.

## Documentation Structure

- `docs/` - Documentation source files
  - `index.md` - Home page
  - `getting-started/` - Installation and quick start guides
  - `guide/` - User guides and tutorials
  - `api/` - API reference documentation
  - `contributing.md` - Contribution guidelines

## Contributing

Contributions are welcome! Please see the [Contributing Guide](docs/contributing.md) for details.

## License

This documentation is licensed under the [MIT License](LICENSE).
