# Bunny Studio MCP server

Order human voice over and audio ads from your AI assistant. The Bunny Studio MCP server lets an AI assistant find voice actors, listen to samples, get a quote, order, pay and review deliverables on [Bunny Studio](https://bunnystudio.com).

This repository describes the hosted server. It does not contain its source code.

## Server URL

https://mcp.bunnystudio.com/mcp

Transport: Streamable HTTP. Sign-in: OAuth with your Bunny Studio account. No install and no API token needed.

## Set it up

Add the URL above as a custom connector or remote MCP server in your AI assistant, then sign in with your Bunny Studio account when asked.

VS Code (GitHub Copilot), in your user `mcp.json`:

    {
      "servers": {
        "bunnystudio": {
          "type": "http",
          "url": "https://mcp.bunnystudio.com/mcp"
        }
      }
    }

Step-by-step guides for Claude, ChatGPT, Cursor, VS Code and other apps: https://bunnystudio.com/integrations/mcp/

## What you can do

- Search voice actors by language, accent, gender, age and style, and listen to their samples
- Get a quote for a voice over or an audio ad from your script
- Create a project and pay with the payment method you choose
- Follow your projects, listen to deliverables, approve them or ask for revisions
- Manage project members, favorites, invoices and quote PDFs

The assistant always asks you before it creates a project or pays.

## Example prompts

- "Find a middle-aged female voice in English (North America) for a 30-second radio ad."
- "How much would a 300-word explainer voice over cost?"
- "Show me the status of my latest project."

## Registry

Official MCP Registry name: `com.bunnystudio/mcp`

## Support

https://bunnystudio.com/integrations/mcp/
