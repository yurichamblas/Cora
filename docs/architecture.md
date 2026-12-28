# Architecture Overview

Cora Agent uses a plugin-plus-backend architecture.

## Runtime Components

- Revit plugin (C#, Revit 2024–2027) and Rhino 8 plugin (C#): chat UI, local execution with the native API, outbound worker connection
- Agent backend (Python, FastAPI + LangGraph): planning, tool selection, human approval, verification, streaming responses
- Worker gateway (WebSocket): routes jobs to the right Revit or Rhino instance without exposing the workstation
- MCP: Cora's tools are available to external MCP clients, and Cora can use external MCP servers

## Core Flow

1. User sends a natural language request from the Revit or Rhino panel.
2. The plugin starts an agent run on the backend and receives progress as SSE events (`text/event-stream`).
3. The agent plans the steps; any step that changes the model pauses for the user's approval.
4. Approved jobs go through the gateway to the plugin, which executes them on the open document (for example wall creation).
5. The agent verifies the result and the plugin renders the final outcome.

## Compatibility Variable

The plugin uses `BIMAGENT_API_BASE` to resolve backend base URL.
Fallback default is local backend (`http://127.0.0.1:8000`).

## Design Principles

- Keep production internals private.
- Expose only safe, educational contracts in this public repository.
- Make demos runnable in minutes.
