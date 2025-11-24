# CLAUDE.md - AI Assistant Guide

**Last Updated:** 2025-11-24
**Repository:** giasu
**Status:** New Repository - Initial Setup

---

## Purpose of This Document

This document serves as a comprehensive guide for AI assistants (like Claude) working on this codebase. It provides context about the project structure, development workflows, coding conventions, and best practices to ensure consistent and high-quality contributions.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Setup](#development-setup)
4. [Development Workflows](#development-workflows)
5. [Coding Conventions](#coding-conventions)
6. [Testing Guidelines](#testing-guidelines)
7. [Git Conventions](#git-conventions)
8. [AI Assistant Guidelines](#ai-assistant-guidelines)
9. [Common Tasks](#common-tasks)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

**Project Name:** giasu
**Repository Owner:** smedia7159

### About This Project

> ⚠️ **Note:** This is a new repository. Update this section with project description, goals, and key features as they are defined.

**Key Technologies:**
- _To be determined based on project requirements_

**Project Goals:**
- _To be defined_

---

## Repository Structure

### Current State
This repository is newly initialized. The structure will be documented as the project evolves.

### Recommended Structure (Update as needed)

```
giasu/
├── src/                    # Source code
│   ├── components/        # Reusable components
│   ├── utils/             # Utility functions
│   ├── services/          # Business logic and API services
│   └── config/            # Configuration files
├── tests/                 # Test files
├── docs/                  # Documentation
├── scripts/               # Build and deployment scripts
├── .github/               # GitHub workflows and templates
├── CLAUDE.md             # This file - AI assistant guide
├── README.md             # Project documentation
└── package.json          # Dependencies (if Node.js project)
```

### Key Files and Their Purposes

_To be documented as files are created_

---

## Development Setup

### Prerequisites

_Document required tools, versions, and environment setup_

Example:
- Programming language/runtime (Node.js, Python, etc.)
- Package manager (npm, pip, etc.)
- Required environment variables
- External dependencies

### Installation Steps

```bash
# Clone the repository
git clone <repository-url>
cd giasu

# Install dependencies
# <package-manager> install

# Set up environment variables
# cp .env.example .env
# Edit .env with your configuration

# Run initial setup
# <setup-command>
```

### Environment Configuration

_Document environment variables and configuration files_

---

## Development Workflows

### Branch Strategy

**Main Branches:**
- `main` / `master` - Production-ready code
- `develop` - Integration branch for features
- `claude/*` - AI assistant feature branches (auto-generated)

**Branch Naming Convention:**
- `feature/<description>` - New features
- `bugfix/<description>` - Bug fixes
- `hotfix/<description>` - Urgent production fixes
- `refactor/<description>` - Code refactoring
- `docs/<description>` - Documentation updates
- `claude/<session-id>` - AI-generated branches

### Development Workflow

1. **Start New Work**
   - Create a new branch from the appropriate base branch
   - Use descriptive branch names

2. **Make Changes**
   - Write clean, documented code
   - Follow established coding conventions
   - Add tests for new functionality

3. **Commit Changes**
   - Write clear, descriptive commit messages
   - Commit logical units of work
   - Reference issue numbers when applicable

4. **Create Pull Request**
   - Provide detailed PR description
   - Link related issues
   - Ensure CI checks pass
   - Request reviews from appropriate team members

### Code Review Process

- All code changes require review before merging
- Address review feedback promptly
- Keep PRs focused and reasonably sized

---

## Coding Conventions

### General Principles

1. **Clarity over Cleverness**
   - Write code that is easy to understand
   - Prefer explicit over implicit
   - Use meaningful variable and function names

2. **Consistency**
   - Follow existing patterns in the codebase
   - Use consistent naming conventions
   - Maintain consistent code formatting

3. **Simplicity**
   - Avoid over-engineering
   - Don't add features beyond requirements
   - Keep functions focused and small

4. **Documentation**
   - Document complex logic
   - Add JSDoc/docstrings for public APIs
   - Keep comments up-to-date with code changes

### Language-Specific Conventions

_To be defined based on chosen technology stack_

### File Organization

- One primary export per file
- Group related functionality together
- Keep files reasonably sized (< 300-400 lines)
- Use clear, descriptive file names

### Naming Conventions

_To be defined based on chosen technology stack_

Example patterns:
- `camelCase` for variables and functions
- `PascalCase` for classes and components
- `UPPER_SNAKE_CASE` for constants
- `kebab-case` for file names

---

## Testing Guidelines

### Testing Strategy

_Define testing approach once tech stack is chosen_

- **Unit Tests:** Test individual functions/components
- **Integration Tests:** Test interactions between modules
- **End-to-End Tests:** Test complete user workflows

### Test Organization

- Co-locate tests with source code, OR
- Mirror source structure in separate `tests/` directory

### Running Tests

```bash
# Run all tests
# <test-command>

# Run specific test file
# <test-command> <file-path>

# Run with coverage
# <test-command> --coverage
```

### Writing Tests

- Write tests for all new functionality
- Maintain high test coverage (aim for >80%)
- Use descriptive test names
- Follow AAA pattern: Arrange, Act, Assert

---

## Git Conventions

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `style` - Code style changes (formatting, etc.)
- `refactor` - Code refactoring
- `test` - Adding or updating tests
- `chore` - Maintenance tasks

**Examples:**
```
feat(auth): add user authentication system

Implement JWT-based authentication with login and logout endpoints

Closes #123
```

```
fix(api): resolve data validation error

Fixed issue where empty strings were not properly validated
```

### Git Best Practices

1. **Commit Often, Push Regularly**
   - Make small, logical commits
   - Push to remote regularly to backup work

2. **Keep History Clean**
   - Avoid committing commented-out code
   - Don't commit sensitive data or credentials
   - Remove debugging statements before committing

3. **Branch Hygiene**
   - Delete branches after merging
   - Keep feature branches up-to-date with base branch
   - Resolve conflicts promptly

---

## AI Assistant Guidelines

### Core Principles for AI Assistants

1. **Read Before Modifying**
   - Always read files before suggesting changes
   - Understand context and existing patterns
   - Don't propose changes to unseen code

2. **Follow Existing Patterns**
   - Match the style and structure of existing code
   - Use established conventions in the codebase
   - Don't introduce new patterns without discussion

3. **Be Conservative with Changes**
   - Only make requested changes
   - Avoid "improvements" beyond the scope
   - Don't refactor unless asked
   - Don't add unnecessary comments or documentation

4. **Security First**
   - Avoid common vulnerabilities (XSS, SQL injection, etc.)
   - Validate user input appropriately
   - Don't expose sensitive information
   - Follow security best practices

5. **Keep It Simple**
   - Don't over-engineer solutions
   - Avoid premature optimization
   - Don't create abstractions for one-time use
   - Trust framework guarantees

### Task Management

- Use TodoWrite tool for multi-step tasks
- Break complex tasks into manageable steps
- Mark todos as in_progress before starting
- Complete todos immediately after finishing

### Tool Usage

- Use specialized tools over bash commands
- Read files with Read tool, not `cat`
- Search with Grep tool, not `grep` command
- Edit files with Edit tool, not `sed`
- Parallelize independent operations

### Communication

- Be concise and direct
- Output text directly, not through echo/comments
- Provide clear error messages
- Explain reasoning when helpful

### Common Mistakes to Avoid

1. ❌ Modifying files without reading them first
2. ❌ Adding features not explicitly requested
3. ❌ Over-documenting simple code
4. ❌ Creating unnecessary abstractions
5. ❌ Adding error handling for impossible scenarios
6. ❌ Introducing backwards-compatibility hacks
7. ❌ Committing without being asked
8. ❌ Using bash for file operations

---

## Common Tasks

### Starting New Development Work

```bash
# Ensure you're on the right branch
git status

# Create and switch to feature branch
git checkout -b feature/your-feature-name

# Make your changes...

# Stage and commit
git add <files>
git commit -m "feat: descriptive message"

# Push to remote
git push -u origin feature/your-feature-name
```

### Running the Application

_To be documented once application is set up_

```bash
# Development mode
# <dev-command>

# Production build
# <build-command>

# Start production server
# <start-command>
```

### Database Operations

_If applicable - document database setup, migrations, seeding_

### API Documentation

_Document API endpoints, authentication, request/response formats_

---

## Troubleshooting

### Common Issues and Solutions

_Document common problems and their solutions as they arise_

### Getting Help

- Check existing documentation
- Review similar code patterns in the codebase
- Consult project maintainers for architectural decisions
- Search issue tracker for similar problems

### Debug Mode

_Document how to enable verbose logging or debug mode_

---

## Maintenance and Updates

### Keeping This Document Current

This document should be updated whenever:
- New conventions are established
- Project structure changes significantly
- New tools or workflows are introduced
- Common issues are identified and solved

### Document Review

- Review quarterly or when major changes occur
- Ensure accuracy and relevance
- Remove outdated information
- Add new sections as needed

---

## Additional Resources

### External Documentation

- [Official Project Website] (if applicable)
- [API Documentation] (if applicable)
- [Design System] (if applicable)

### Related Projects

_Link to related repositories or projects_

### Team Contacts

_Document key team members and their areas of responsibility_

---

## Appendix

### Technology Stack

_To be documented as technologies are chosen_

### Architecture Decisions

_Document key architectural decisions and their rationale_

### Performance Considerations

_Document performance requirements and optimization strategies_

### Security Considerations

_Document security requirements and guidelines_

---

**Note to Future Contributors:** This document is a living guide. Please keep it updated as the project evolves. Your future self (and other AI assistants) will thank you!
