# Claude Code in GitHub Codespaces

A minimal test project for running Claude Code inside a GitHub Codespace and using it through VS Code for the web.

## Start a Codespace

1. Open this repository on GitHub.
2. Select **Code** → **Codespaces** → **Create codespace on main**.
3. Wait for the dev container to build. Codespaces opens the workspace in VS Code for the web.
4. Open the integrated terminal and run:

   ```sh
   claude
   ```

On first launch, Claude Code will guide you through authentication. Follow the URL and verification steps it prints. The Anthropic Claude Code extension is also installed in the Codespace.

## What's included

- A `.devcontainer` configuration based on Microsoft's Node.js dev container image.
- Claude Code CLI, installed in the container.
- The Anthropic Claude Code VS Code extension.

## Authentication and secrets

Authenticate interactively when you run `claude`, or configure an `ANTHROPIC_API_KEY` Codespaces secret in GitHub settings if you use API-key authentication. Never commit API keys, access tokens, or other credentials to this repository.
