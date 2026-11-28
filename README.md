# Hireal Zypher Agent

Hireal Zypher Agent is a small Deno + TypeScript AI agent, built on the Zypher agent framework with Anthropic Claude and the Firecrawl MCP server, that crawls the web to answer research tasks for Hireal.

A Zypher Agent implementation for Hireal, powered by Anthropic's Claude and Firecrawl MCP server.

Related product: Hunter by Hireal, https://www.hiagent.pro

## Features

- Runs a Zypher `ZypherAgent` with the Anthropic model provider (`claude-sonnet-4-20250514`)
- Connects the Firecrawl MCP server (`npx -y firecrawl-mcp`) as a tool for web search and crawling
- Streams agent events to the terminal in real time
- Default task: find the latest AI news; change the prompt in `main.ts` to run any task

## How it works / tech stack

Deno 2 and TypeScript, `@zypher/agent` from JSR, Anthropic Claude as the model, Firecrawl through the Model Context Protocol (MCP), and `rxjs-for-await` to consume the event stream. Everything is in `main.ts`.

## Prerequisites

- Deno 2.0+ ([install here](https://deno.land))
- API Keys:
  - Anthropic API key ([get here](https://console.anthropic.com))
  - Firecrawl API key ([get here](https://firecrawl.dev))

## Getting started

1. Clone the repository:
```bash
git clone https://github.com/SimonSaysGiveMeSmile/hireal-zypher.git
cd hireal-zypher
```

2. Install dependencies:
```bash
deno install
```

3. Set up environment variables:
`main.ts` reads `ANTHROPIC_API_KEY` and `FIRECRAWL_API_KEY` from the environment and stops if either is missing:
```bash
export ANTHROPIC_API_KEY=...
export FIRECRAWL_API_KEY=...
```

4. Run the agent:
```bash
deno task start
```

Or use the dev task for watch mode:
```bash
deno task dev
```

## Usage

The agent is configured to find the latest AI news using web crawling capabilities via Firecrawl MCP server.

You can modify the task in `main.ts` to run different tasks:

```typescript
// Ask questions
agent.runTask("What are the benefits of using AI agents?")

// Give instructions
agent.runTask("Write a hello world program in TypeScript")

// Request analysis
agent.runTask("List the pros and cons of different programming languages")
```

## Interactive CLI Mode

For an interactive experience, you can use the built-in terminal interface:

```typescript
import { runAgentInTerminal } from "@zypher/agent";

await runAgentInTerminal(agent, "claude-sonnet-4-20250514");
```

## Project Structure

- `main.ts` - Main agent implementation
- `deno.json` - Deno configuration and tasks
- `.env` - Environment variables (not in git)

## Resources

- [Zypher Agent Documentation](https://zypher.dev)
- [Deno Documentation](https://deno.land/docs)
- [Anthropic API](https://docs.anthropic.com)
- [Firecrawl MCP](https://firecrawl.dev)

