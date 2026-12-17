# Bunny Studio MCP server

Hire professional voice actors and order human voice overs and audio ads directly from your AI agent. The [Bunny Studio](https://bunnystudio.com) MCP connector works with Claude, ChatGPT, Gemini, Grok, Perplexity, Mistral, Claude Code, Cursor, VS Code, and other apps that support the Model Context Protocol (MCP). Search for professional voices, listen to samples, get quotes, place and pay for orders, and review delivered recordings, all from your chat.

This repository describes the hosted server. It does not contain its source code.

## Server URL

https://mcp.bunnystudio.com/mcp

Transport: Streamable HTTP. Sign-in: OAuth with your Bunny Studio account. No install and no API token needed.

## Set it up

Add the URL above as a custom connector or remote MCP server in your AI agent, then sign in with your Bunny Studio account when asked.

VS Code (GitHub Copilot), in `~/.copilot/mcp-config.json` (all workspaces) or `.mcp.json` at the root of a workspace:

    {
      "mcpServers": {
        "bunnystudio": {
          "type": "http",
          "url": "https://mcp.bunnystudio.com/mcp"
        }
      }
    }

Step-by-step guides for Claude, ChatGPT, Gemini, Grok, Perplexity, Mistral, Cursor, VS Code and other apps: https://bunnystudio.com/integrations/mcp/

## How to order a voice over or audio ad from your AI agent

1. Ask your agent for what you need from Bunny Studio. See the [example requests](#example-requests) below.
2. If Bunny Studio is not connected yet, your agent can give you the link to connect it. You do this once.
3. Give it the script, the language and the voice you want. It shows you the price.
4. Confirm the project and choose how to pay. Creating the project never charges you.
5. Review the recording in the chat: approve it or ask for a revision.

## Example requests

- **Find a voice:** *"I'm making a 30-second commercial and need a professional voice actor. I'd like to find one on Bunny Studio from this chat."*
- **Get a price:** *"I have a script and want to know how much a professional voice over would cost at Bunny Studio."*
- **Order an audio ad:** *"I own a coffee shop and want Bunny Studio to make an audio ad for it: write the script, record it with a professional voice actor and mix it with music."*
- **Radio ad with a specific voice:** *"I have the script for a 30-second radio ad and want it read in US English by a middle-aged woman. I'd like to know what that costs at Bunny Studio."*
- **Fast voice over in Italian:** *"I need a voice over in Italian with a young adult male voice from Bunny Studio, as fast as possible."*
- **Review what was delivered:** *"I ordered a voice over on Bunny Studio and want to review what was delivered."*

## What you can do

- Search voice actors by language, accent, gender, age and style, and listen to their samples
- Get a quote for a voice over or an audio ad from your script
- Create a project and pay with the payment method you choose
- Follow your projects, listen to deliverables, approve them or ask for revisions
- Manage project members, favorites, invoices and quote PDFs

## What you approve

- **Orders.** You first see a preview with the script (or the brief, when Bunny Studio writes the ad), the specs and the price with its currency. The server creates a project only from a preview with a price, and the agent is told to wait for your yes in the chat; the server does not show its own dialog for this step. Creating a project does not charge you: you choose the payment method afterwards.
- **Payments.** You choose how to pay. A charge to your account balance or Net Terms credit line needs your confirmation of the project, the amount with its currency, the payment method and the account that pays. Card and PayPal payments happen on the Bunny Studio website, through a payment link.
- **Changes that cost money or cannot be undone.** Paid revisions and add-ons, cancellations, approving or rejecting a deliverable and choosing a contest winner need your confirmation. You see what will happen, and the fee or a warning that one may apply.
- **Access changes.** Inviting people, changing project owners, archiving a project and changing your default workspace need your confirmation too.

For payments from your account, these changes and access changes, the server asks for your confirmation in a dialog when your app supports it. Otherwise the first request does nothing and returns a summary, and the action runs only when the agent repeats the request after your yes in the chat.

Some actions run without this extra confirmation, for example a revision or an add-on that the quote shows is free.

## Registry

Official MCP Registry name: `com.bunnystudio/mcp`

## Support

https://bunnystudio.com/integrations/mcp/

## License

[MIT](LICENSE), for the files in this repository.

The Bunny Studio name and logo, including `assets/logo.png`, are not covered by this license.
