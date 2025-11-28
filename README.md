# My Claude Marketplace

A custom Claude Code marketplace with useful plugins for enhancing your Claude Code experience.

## About

This marketplace provides a collection of plugins that extend Claude Code's functionality. Each plugin is designed to demonstrate best practices and provide useful utilities for common development tasks.

## Available Plugins

### hello-world
**Category:** Utilities
**Version:** 1.0.0

A simple hello world plugin demonstrating basic slash commands. Perfect for learning how Claude Code plugins work.

**Commands:**
- `/hello` - Greet the user with a friendly hello message and display the current date and time

### git-helper
**Category:** Development
**Version:** 1.0.0

Git utility commands for common operations to streamline your version control workflow.

**Commands:**
- `/git-status` - Get a comprehensive summary of your repository state including branch, staged/unstaged changes, and untracked files

## Installation

### Adding This Marketplace to Claude Code

1. Open Claude Code
2. Access the settings/configuration
3. Add this marketplace URL (once hosted on GitHub or other Git service)
4. Install the plugins you want to use

### Using Plugins

Once installed, plugins are available through slash commands. For example:
```
/hello
/git-status
```

## Repository Structure

```
my-claude-marketplace/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace catalog
├── plugins/
│   ├── hello-world/              # Hello world example plugin
│   └── git-helper/               # Git utility commands
├── .gitignore
└── README.md
```

## For Plugin Developers

### Creating a New Plugin

1. Create a new directory under `plugins/`
2. Add a `plugin.json` manifest file
3. Create your commands, agents, or hooks
4. Update `.claude-plugin/marketplace.json` to include your plugin

### Plugin Structure

Each plugin should follow this structure:
```
plugins/your-plugin/
├── plugin.json           # Required: Plugin manifest
├── commands/             # Optional: Slash commands
├── agents/              # Optional: Custom agents
└── hooks/               # Optional: Event hooks
```

## Contributing

Contributions are welcome! To add a new plugin:

1. Fork this repository
2. Create your plugin in the `plugins/` directory
3. Update `marketplace.json` with your plugin details
4. Submit a pull request

Please ensure your plugin:
- Has a valid `plugin.json` manifest
- Includes clear documentation
- Follows naming conventions (kebab-case)
- Has been tested with Claude Code

## License

This marketplace and its plugins are available for use with Claude Code.

## Support

For issues or questions:
- Open an issue in this repository
- Check the [Claude Code documentation](https://code.claude.com/docs)

---

Built with Claude Code
