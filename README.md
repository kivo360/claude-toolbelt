# Claude Toolbelt

A personal collection of professional Claude Code plugins for database development, automation, and productivity tools.

## 🚀 Overview

Claude Toolbelt is a curated marketplace of high-quality Claude Code plugins designed to enhance your development workflow. Each plugin is thoroughly tested, documented, and follows Claude Code best practices.

## 📦 Available Plugins

### 🔄 asyncpg-to-sqlalchemy-converter

**Convert asyncpg code in FastAPI projects to SQLAlchemy 2.0+ with async support, optimized for Supabase integration.**

**Features:**
- Automatic asyncpg detection and conversion
- Supabase integration optimizations
- Rollback support and validation
- Model generation from database schema
- Performance analysis and benchmarking

**Installation:**
```bash
/plugin install asyncpg-to-sqlalchemy-converter
```

**Quick Start:**
```bash
/convert-asyncpg-to-sqlalchemy --supabase --path ./your-fastapi-project
```

## 🛠️ Installation

### Add Marketplace

```bash
/plugin marketplace add kivo360/claude-toolbelt
```

### Install Individual Plugins

```bash
/plugin install asyncpg-to-sqlalchemy-converter
```

### List Available Plugins

```bash
/plugin marketplace list
```

## 📋 Requirements

- Claude Code 2.0.13 or higher
- Python 3.8+ (for Python-based plugins)
- Dependencies vary by plugin (see individual plugin docs)

## 🏗️ Plugin Categories

### Database
Database and ORM tools for migration, conversion, and optimization.

### Productivity
Tools for automation, workflow enhancement, and developer efficiency.

### Development
Development workflow tools, testing utilities, and code quality enhancers.

## 🔒 Security & Trust

All plugins in this marketplace:
- Are open source and auditable
- Follow Claude Code security best practices
- Use minimal, well-vetted dependencies
- Include comprehensive documentation and testing

## 🤝 Contributing

This is a personal collection of plugins. For plugin development guidelines:

1. Follow Claude Code plugin development standards
2. Include comprehensive tests and documentation
3. Use semantic versioning
4. Follow the existing project structure

## 📄 License

MIT License - see LICENSE file for details.

## 🔗 Links

- [Claude Code Documentation](https://code.claude.com/docs)
- [Plugin Development Guide](https://code.claude.com/docs/en/plugin-development)
- [Plugin Marketplace Documentation](https://code.claude.com/docs/en/plugin-marketplaces)

---

**Enhance your Claude Code experience with professional plugins!** 🚀

*Installation command: `/plugin marketplace add kivo360/claude-toolbelt`*