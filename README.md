# Venus CLI

A command-line interface tool for managing HTML5 games on the Venus platform. This CLI helps developers create, update, and manage their games efficiently.

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Commands](#commands)
  - [login](#login)
  - [init](#init)
  - [deploy](#deploy)
  - [list-games](#list-games)
  - [update](#update)
  - [game](#game-commands)
- [Usage Examples](#usage-examples)
- [Troubleshooting](#troubleshooting)

## Installation

### Quick Install (Recommended)

#### macOS/Linux

Install Venus CLI with a single command:

```bash
curl -fsSL https://github.com/series-ai/venus_cli_releases/releases/latest/download/install.sh | bash
```

The installer will:
- Automatically detect your OS and architecture (supports x64 and ARM64)
- Download the correct binary
- Install it to `~/.local/bin` (user directory, no sudo required)
- Make it executable and ready to use
- Automatically add the install directory to your PATH if needed

#### Windows (PowerShell)

```powershell
irm https://github.com/series-ai/venus_cli_releases/releases/latest/download/install.ps1 | iex
```

The installer will:
- Automatically detect your architecture (supports x64 and ARM64)
- Download the correct binary
- Install it to `%LOCALAPPDATA%\Programs\Venus`
- Optionally add the installation directory to your PATH (you'll be prompted)

#### Verify Installation

After installation, verify that Venus CLI is installed correctly:

```bash
venus --help
```

You should see the list of available commands and options.

## Quick Start

### Publishing a NEW game to Venus

```bash
# 1. Login to Venus (required for authentication)
venus login

# 2. Initialize a new game (creates game.config.json automatically)
venus init

# 3. Deploy your game
venus deploy

# List your games
venus list-games
```

## Configuration

### Authentication

Before using the CLI, you need to authenticate with your Venus account:

```bash
venus login
```

This will open a browser window for you to sign in with your Venus credentials. Your session will be saved locally in `~/.venus/` (or `%APPDATA%\.venus\` on Windows) and automatically refreshed when needed.

**Login Options:**
- `--force`: Force a new login even if you're already authenticated
- `--env`: Specify the environment to login to

**Note:** Your credentials are stored securely on your local machine. The CLI never stores your password directly.

### Game Configuration

The CLI uses a `game.config.json` file to store your game's configuration:

```json
{
  "gameId": "your-game-id",
  "relativePathToBuildFolder": "./dist",
  "usesPreloader": false
}
```

This file is created automatically when you run `venus init` and makes future deployments easier by storing your game ID and build path.

### Data Storage Locations

The Venus CLI stores configuration data in the following locations:
- **Session data**: `~/.venus_cli/` (macOS/Linux) or `%USERPROFILE%\.venus_cli\` (Windows)
- **Game configuration**: `game.config.json` in your project directory

## Commands

### login

Authenticate with your Venus account.

```bash
venus login
```

**Options:**
- `--force`: Force a new login even if you're already authenticated
- `--env`: Specify the environment to login to

**What it does:**
1. Opens a browser window for authentication
2. Saves your session locally in `~/.venus_cli/`
3. Automatically refreshes your session when it expires

**Note:** You need to login before using commands like `init`, `deploy`, and `list-games`.

### init

Initializes a new game on Venus. This is the first command you should run when setting up a new game.

```bash
venus init
```

**Options:**
- `--name`: The name of your game
- `--description`: Description of your game
- `--build-path`: Path to your game's distribution/build folder
- `--uses-preloader`: Whether the game uses the Venus SDK
- `--override`: Should override old game config file if it exists
- `--env`: Environment to create the game in

**What it does:**
1. Prompts for game details (name, description, build path) if not provided
2. Creates a new game on Venus
3. Creates a `game.config.json` file in your current directory with the game ID and settings

**Interactive Mode:**
If you don't provide options, the CLI will prompt you for:
- Game Name
- Game Description
- Path to game build folder (default: `./dist`)
- Whether your game uses the Venus SDK

### deploy

Deploys a new version of your game. This is the main command for publishing updates.

```bash
venus deploy
```

**Options:**
- `--game-id`: The game ID to deploy (reads from `game.config.json` if not provided)
- `--build-path`: Path to your game's distribution/build folder
- `--bump`: Version bump type - `major`, `minor`, or `patch` (default: `minor`)
- `--uses-preloader`: Whether the game uses the Venus SDK
- `--public`: Make this version visible on the explore page
- `--env`: Environment to deploy to

**Version Bumping:**
- `major`: 1.0.0 → 2.0.0 (breaking changes)
- `minor`: 1.0.0 → 1.1.0 (new features)
- `patch`: 1.0.0 → 1.0.1 (bug fixes)

**What it does:**
1. Zips your game distribution folder
2. Uploads the new version to Venus storage
3. Creates a new version entry for your game
4. Updates the `dev` tag to point to the new version
5. Optionally sets the version as public (visible in explore page)
6. Returns OneLink URLs for both public and unlisted access

**Example:**
```bash
# Deploy with default settings (uses game.config.json)
venus deploy

# Deploy with a patch bump
venus deploy --bump patch

# Deploy and make public immediately
venus deploy --public
```

### list-games

Lists all your games on Venus.

```bash
venus list-games
```

**Options:**
- `--env`: Environment to list games from

**Output includes:**
- Game ID
- Game name
- Current version
- Last update timestamp

### update

Update the Venus CLI to the latest version.

```bash
venus update
```

**What it does:**
1. Checks your current installed CLI version
2. Fetches the latest version available from GitHub releases
3. If a newer version is available, automatically downloads and installs it
4. If you're already on the latest version, informs you that no update is needed

**How it works:**
- Automatically detects your operating system (Windows, macOS, or Linux) and architecture (x64 or ARM64)
- Downloads the appropriate binary package for your platform
- Replaces your current installation with the new version
- Creates a backup of the old executable (.bak file)
- The update process is automatic and seamless

**Note:** The CLI automatically checks for updates when you run any command and will display a notification if a new version is available.

## Game Commands

Advanced commands for managing your game are available under the `game` subcommand.

### game info

Prints detailed information about your game.

```bash
venus game info
```

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--env`: Environment to fetch info from

**Output includes:**
- Game ID
- Name
- Description
- Created date
- Latest version
- Tags and their configurations

### game configure

Update the local game configuration file.

```bash
venus game configure
```

**Options:**
- `--game-id`: The game ID
- `--build-path`: Path to your game's distribution/build folder
- `--uses-preloader`: Whether the game uses the Venus SDK

**What it does:**
Creates or updates the `game.config.json` file in your current directory.

### game set-name

Updates the name of your game.

```bash
venus game set-name --name "New Game Name"
```

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--name`: The new name for your game
- `--env`: Environment to update

### game set-description

Updates the description of your game.

```bash
venus game set-description --description "New description"
```

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--description`: The new description for your game
- `--env`: Environment to update

### game list-versions

Lists all versions of your game.

```bash
venus game list-versions
```

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--env`: Environment to list versions from

### game upload-build

Uploads a new build of your game without updating tags. Use this for advanced workflows where you want to upload a version but configure tags separately.

```bash
venus game upload-build
```

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--build-path`: Path to your game's distribution/build folder
- `--bump`: Version bump type - `major`, `minor`, or `patch` (default: `minor`)
- `--uses-preloader`: Whether the game uses the Venus SDK
- `--env`: Environment to upload to

**Note:** After uploading, you'll need to run `venus game update-tag` to make the version accessible.

### game list-server-configs

Lists all server configs for your game.

```bash
venus game list-server-configs
```

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--env`: Environment to list configs from

### game upload-server-config

Uploads a new server config for your game.

```bash
venus game upload-server-config
```

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--env`: Environment to upload to

### game list-runtime-configs

Lists all runtime configs for your game.

```bash
venus game list-runtime-configs
```

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--env`: Environment to list configs from

### game set-public

Sets your game visible on the explore page in Venus.

```bash
venus game set-public
```

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--version`: Which version to set public (latest by default)
- `--env`: Environment to update

**What it does:**
Makes your game discoverable in search results and visible on your public profile.

### game set-private

Hides your game from the explore page in Venus.

```bash
venus game set-private
```

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--env`: Environment to update

**Note:** The game will still be accessible via OneLink, but won't appear in search results.

### game list-tags

Lists all tags for your game.

```bash
venus game list-tags
```

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--tag`: Filter by specific tag
- `--env`: Environment to list tags from

### game update-tag

Updates or creates a tag for your game. Tags are used to point to specific versions with optional configurations.

```bash
venus game update-tag <tag-name>
```

**Arguments:**
- `tag-name`: Name of the tag to update

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--version`: Version ID to point the tag to
- `--server-config-id`: Server config ID to use
- `--runtime-config-id`: Runtime config ID to use
- `--unset-version`: Unset the version ID
- `--unset-server-config-id`: Unset the server config ID
- `--env`: Environment to update

### game delete-tag

Deletes a specific tag for your game.

```bash
venus game delete-tag <tag-name>
```

**Arguments:**
- `tag-name`: Name of the tag to delete

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--env`: Environment to delete from

### game add-editors

Add people who can edit your game.

```bash
venus game add-editors <emails>
```

**Arguments:**
- `emails`: Email addresses of the editors to add (space-separated)

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--env`: Environment to update

### game remove-editors

Remove people who can edit your game.

```bash
venus game remove-editors <emails>
```

**Arguments:**
- `emails`: Email addresses of the editors to remove (space-separated)

**Options:**
- `--game-id`: The game ID (reads from `game.config.json` if not provided)
- `--env`: Environment to update

## Usage Examples

### Example 1: Creating and Deploying a New Game

```bash
# Step 1: Login to Venus
venus login

# Step 2: Initialize your game
venus init
# Prompts for: Game Name, Description, Build Path, Uses Venus SDK

# Step 3: Deploy your game
venus deploy

# Step 4: Make it public (optional)
venus game set-public
```

### Example 2: Deploying Updates

```bash
# Make changes to your game...
# Build your game to ./dist

# Deploy with a patch bump (1.0.0 → 1.0.1)
venus deploy --bump patch

# Deploy with a minor bump (1.0.1 → 1.1.0)
venus deploy --bump minor

# Deploy with a major bump (1.1.0 → 2.0.0)
venus deploy --bump major

# Deploy and make public immediately
venus deploy --bump minor --public
```

### Example 3: Typical Development Workflow

```bash
# Initial setup
venus login
venus init

# First deployment
venus deploy

# Iterate on your game...
# Build your changes

# Quick deploy (uses game.config.json for all settings)
venus deploy

# Check your game info
venus game info

# View all versions
venus game list-versions

# Check all your games
venus list-games
```

### Example 4: Advanced Tag Management

```bash
# Upload a build without updating tags
venus game upload-build --bump patch

# Update the 'dev' tag to point to the new version
venus game update-tag dev --version 1.0.2

# List all tags
venus game list-tags

# Delete a custom tag
venus game delete-tag beta
```

### Example 5: Team Collaboration

```bash
# Add editors to your game
venus game add-editors "teammate@example.com"

# Add multiple editors
venus game add-editors "dev1@example.com dev2@example.com"

# Remove an editor
venus game remove-editors "former-teammate@example.com"
```

## Troubleshooting

### Common Issues

1. **"Session expired" or authentication errors**
   - Run `venus login` to authenticate
   - If already logged in, try `venus login --force` to force a new login session
   - Your session is automatically refreshed, but if you encounter issues, re-login

2. **"Failed to upload file" error**
   - Check your internet connection
   - Ensure you're logged in with `venus login`
   - Verify the game distribution folder exists and is not empty

3. **"Game dist folder does not exist" error**
   - Verify the path to your game's build folder is correct
   - Ensure you're using the full path or correct relative path
   - Check that the path in `game.config.json` is correct if using auto-detection

4. **"Unable to load game config" error**
   - Make sure you're running the command from the directory containing `game.config.json`
   - Run `venus init` to create a new game config
   - Or use `venus game configure` to update an existing config
   - Verify the `game.config.json` file is valid JSON

5. **"Game not found" error**
   - Ensure you've created the game using `venus init` first
   - Verify the game ID in `game.config.json` is correct
   - Check if you have access to edit this game with `venus list-games`

6. **"No changes detected in build folder" warning**
   - This means your build folder hasn't changed since the last deploy
   - Make sure you've rebuilt your game before deploying

7. **Version conflicts**
   - When deploying, the version must be higher than the current version
   - Use appropriate bump type (major, minor, patch)

8. **PATH not updated after installation (macOS/Linux)**
   - The installer automatically adds `~/.local/bin` to your PATH
   - You may need to reload your shell: `source ~/.bashrc` (or `~/.zshrc` for zsh)
   - Or simply open a new terminal window
   - To verify: run `echo $PATH` and check if `~/.local/bin` is listed
   - If you used a custom install directory, make sure it's in your PATH

### Getting Help

- Check the command help: `venus --help`
- Check specific command help: `venus <command> --help` (e.g., `venus login --help`, `venus deploy --help`)
- Check game subcommand help: `venus game <command> --help` (e.g., `venus game info --help`)
- Review the error messages carefully - they often contain helpful information
- Make sure you're on the latest version by running `venus update`
- Check the [GitHub releases](https://github.com/series-ai/venus_cli_releases/releases) for changelogs and known issues

### Additional Tips

- **Always work from your project directory**: The CLI looks for `game.config.json` in your current directory
- **Use `--help` liberally**: Every command has detailed help available with the `--help` flag
- **Keep the CLI updated**: Run `venus update` regularly to get the latest features and bug fixes
- **Backup your game.config.json**: Keep this file in version control for team collaboration

## License

[Include license information here]

## Contributing

[Include contribution guidelines if applicable]
