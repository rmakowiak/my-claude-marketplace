# My Claude Marketplace

Development lifecycle marketplace for GitHub issue management and testing workflows.

## About

This marketplace provides a comprehensive plugin for managing your complete development lifecycle, from GitHub issue creation through implementation, testing, and review workflows.

## Available Plugin

### dev-lifecycle
**Category:** Development
**Version:** 1.0.0

Complete development workflow automation for GitHub issues and testing processes.

#### GitHub Issue Commands

- `/github-issue-create` - Create a new GitHub issue
- `/github-issue-implement` - Implement a GitHub issue
- `/github-issue-update` - Update an existing GitHub issue
- `/github-issue-commit` - Commit changes for an issue
- `/github-issue-review` - Review an issue implementation
- `/github-issue-review-prepare` - Prepare review environment
- `/github-issue-review-fix` - Fix review feedback
- `/github-issue-review-cleanup` - Clean up review environment

#### Testing Commands

- `/test` - Run tests
- `/test-resolve-failed` - Resolve failed test
- `/test-resolve-failed-e2e` - Resolve failed E2E test

## Installation

### Adding This Marketplace to Claude Code

1. Open Claude Code settings
2. Navigate to marketplace configuration
3. Add this marketplace URL (once hosted on GitHub or Git service)
4. Install the dev-lifecycle plugin

### Using Commands

Once installed, all commands are available as slash commands:

```
/github-issue-create
/github-issue-implement
/test
/test-resolve-failed
```

## Repository Structure

```
my-claude-marketplace/
├── .claude-plugin/
│   └── marketplace.json       # Marketplace catalog
├── plugins/
│   └── dev-lifecycle/         # Development lifecycle plugin
│       ├── plugin.json        # Plugin manifest
│       └── commands/          # All command definitions
│           ├── github-issue/  # GitHub issue workflows
│           └── test/          # Testing workflows
├── .gitignore
└── README.md
```

## Contributing

To extend this marketplace:

1. Fork this repository
2. Add new commands to the dev-lifecycle plugin or create new plugins
3. Update `marketplace.json` and `plugin.json` as needed
4. Submit a pull request

## Support

- Open issues in this repository
- Check [Claude Code documentation](https://code.claude.com/docs)

---

Built with Claude Code
