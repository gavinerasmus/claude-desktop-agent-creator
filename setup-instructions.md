# Claude Desktop Agent Setup Instructions

## Prerequisites
- Claude Desktop installed and configured
- Basic familiarity with Claude Desktop agent configuration
- Agent specification files (description.md and instructions.md) ready

## Step 1: Locate Claude Desktop Configuration

### macOS
```bash
~/Library/Application Support/Claude/claude_desktop_config.json
```

### Windows
```bash
%APPDATA%\Claude\claude_desktop_config.json
```

### Linux
```bash
~/.config/Claude/claude_desktop_config.json
```

## Step 2: Create Agent Directory Structure

Create a dedicated directory for your agent:

```bash
mkdir ~/my-specialized-agent
cd ~/my-specialized-agent
```

Place your agent files in this directory:
- `description.md` - Agent description and capabilities
- `instructions.md` - Detailed instructions and behavior guidelines

## Step 3: Configure Claude Desktop

Edit your `claude_desktop_config.json` file to include your agent:

```json
{
  "agents": {
    "my-agent-name": {
      "description_path": "/absolute/path/to/your/agent/description.md",
      "instructions_path": "/absolute/path/to/your/agent/instructions.md"
    }
  }
}
```

**Important**: Use absolute paths to ensure Claude Desktop can locate your files.

## Step 4: Restart Claude Desktop

After updating the configuration:
1. Quit Claude Desktop completely
2. Relaunch Claude Desktop
3. Your agent should now be available in the agent selector

## Step 5: Test Your Agent

1. Select your agent from the dropdown menu in Claude Desktop
2. Send a test message to verify it's working correctly
3. Check that the agent responds according to its instructions

## Troubleshooting

### Agent Not Appearing
- Verify the JSON syntax in your config file
- Ensure file paths are absolute and correct
- Check that the agent files exist at the specified paths
- Restart Claude Desktop after making changes

### Agent Not Behaving as Expected
- Review the instructions.md file for clarity
- Test with simple prompts first
- Check for conflicting instructions or unclear guidance

### File Path Issues
- Always use absolute paths (starting with `/` on macOS/Linux or `C:\` on Windows)
- Avoid spaces in directory names or escape them properly
- Ensure you have read permissions for the agent files

## Configuration Template

Here's a complete configuration template:

```json
{
  "agents": {
    "data-analyst": {
      "description_path": "/Users/username/agents/data-analyst/description.md",
      "instructions_path": "/Users/username/agents/data-analyst/instructions.md"
    },
    "code-reviewer": {
      "description_path": "/Users/username/agents/code-reviewer/description.md",
      "instructions_path": "/Users/username/agents/code-reviewer/instructions.md"
    }
  }
}
```

## Best Practices

- **Version Control**: Keep your agent files in version control
- **Backup**: Regularly backup your Claude Desktop configuration
- **Testing**: Test agents thoroughly before deploying to production use
- **Documentation**: Maintain clear documentation for each agent's purpose
- **Naming**: Use descriptive names for agents to avoid confusion

## Next Steps

Once your agent is configured and working:
1. Create example prompts to test different capabilities
2. Document common use cases and workflows
3. Iterate on the instructions based on real usage
4. Consider creating additional specialized agents for different tasks