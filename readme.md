# Google ADK TypeScript Demo Agent
Agent Development Kit (ADK) is a framework from Google used to build AI agents that can reason, call tools, and interact with external functions while using models like Google Gemini.

It provides abstractions such as LlmAgent for the agent logic and FunctionTool for defining tools the agent can use. In this demo project, the agent was written in TypeScript and configured to run using the Gemini API with the API key loaded from a .env file. The getCurrentTime function was implemented as a FunctionTool, which defines a name, parameters, and an execute function describing what the tool does. When the agent receives a prompt asking for the time in a city, the language model decides to call this tool based on its description in the agent’s instructions.

# Project Overview

This demo agent:

-   Uses **TypeScript** for the agent implementation
-   Uses **Google ADK** as the agent framework
-   Uses **Gemini API** as the LLM backend
-   Loads the API key from a **.env file**
-   Can run in **CLI mode** or **web GUI mode**
-   Includes a simple mock tool (`getCurrentTime`) to demonstrate ADK
    tools

The project structure looks like this:

    my-agent/
    │
    ├── agent.ts
    ├── package.json
    ├── .env
    └── node_modules/

# Requirements

Before running this project make sure you have:

-   Node.js **24.13.0 or later**
-   npm **11.8.0 or later**

You can check with:

    node -v
    npm -v

# Gemini API Key Setup

The agent uses the **Gemini API**, so an API key is required.

You can create one from:

Google AI Studio's API Keys

Once you have the key, create a `.env` file in the project folder.

    echo 'GEMINI_API_KEY="YOUR_API_KEY"' > .env

This stores the API key as an **environment variable**.

The ADK framework automatically reads this value from the `.env` file
when the agent runs.

This keeps the API key **separate from the code** and avoids exposing it
in source files.

# Running the Agent

There are two main ways to run the agent.

## 1. Run in Terminal (CLI)

    npx adk run agent.ts

This starts an **interactive command-line session** where you can chat
with the agent.

Example:

    What time is it in Tokyo?

The agent will call the `getCurrentTime` tool.


# Run with Web Interface

You can also run the agent with a simple web UI.

    npx adk web

This starts a local development server.

Open:

    http://localhost:8000

From the interface you can:

-   Select the agent
-   Send prompts
-   See tool calls
-   Debug responses

⚠️ The ADK web UI is **for development only** and should not be used in
production.
