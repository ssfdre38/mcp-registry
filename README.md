# MCP Servers App Registry

This repository hosts the central application store registry for `ash-server-cs`. The registry is used by the server to display a one-click App Store tab inside the admin panel, facilitating instant configuration and initialization of Model Context Protocol (MCP) servers on-the-fly.

## Registry File Format

The registry is declared inside `registry.json` using the following schema format:

```json
{
  "servers": [
    {
      "id": "unique-server-identifier",
      "name": "Human Readable Server Name",
      "description": "Short summary of what capabilities the server adds to the models.",
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@npm/package-name", "{VAR_NAME}"],
      "env_variables": [
        {
          "name": "VAR_NAME",
          "description": "User description showing what inputs should go here.",
          "required": true,
          "placeholder": "Example placeholder..."
        }
      ]
    }
  ]
}
```

### Argument Substitution

Any argument strings containing `{VAR_NAME}` will automatically be replaced by the dynamic values supplied by the administrator inside the configuration form, aligning the argument array correctly for subprocess execution.

---

## Contributing New Apps

1. Fork this repository.
2. Add your high-quality stdio or http MCP server entry directly into `registry.json`.
3. Open a Pull Request detailing the purpose and usage of the server.
