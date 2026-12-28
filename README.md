# Cora Agent — Public Showcase

**An AI agent that works inside Revit and Rhino.** Describe what you need in plain language; Cora plans it, runs native tools on the open model, asks for your approval before anything changes, and checks the result.

[Website](https://www.coraagent.xyz/) · [Demo](https://www.coraagent.xyz/#demo) · [Docs](https://docs.coraagent.xyz/)

![Cora Agent](assets/hero/hero-main.png)

> This repository is a public showcase: architecture, capabilities and small runnable samples. The product source code is private; a live demo is available on request.

## At a glance

| | |
|---|---|
| **Hosts** | Autodesk Revit 2024 · 2025 · 2026 · 2027, Rhino 8 |
| **Native tools** | 180 Revit tools in the plugin (C#), with a Rhino toolset on RhinoCommon |
| **Agent** | Plan → execute → verify loop with human approval before model changes |
| **Models** | OpenAI, Anthropic Claude and Google Gemini, plus local models via Ollama on the workstation |
| **Interop** | Works as an MCP server (use Cora's Revit tools from Claude Desktop and other MCP clients) and as an MCP client |

## What it does

- **Modeling:** levels, grids, walls, floors, roofs, doors, windows, curtain walls, stairs, railings, rooms and openings.
- **Documentation:** floor/ceiling plans, sections, elevations, 3D views, sheets, view templates, schedules, dimensions and batch PDF export with naming standards.
- **Model intelligence:** scans the model, queries elements and parameters, audits warnings and organizes the project browser.
- **GIS & site:** imports GIS datasets, reprojects coordinates and prepares packages for Revit (including topography).
- **Knowledge:** answers from your own project documents (RAG over PDF/DOCX).
- **Rhino:** reads selection and geometry and applies geometry changes, each one undoable.

## Safe by design

Changing a production BIM model is not like generating text. Cora is built around that:

- **Human in the loop:** every change to the model is proposed first and runs only after you approve it in Revit or Rhino. Approvals survive restarts.
- **Change ledger:** each applied change is recorded and can be inspected or undone.
- **Verification:** after a change, Cora reads the model again and checks that what was asked for actually happened.
- **No double changes:** in Rhino, every change carries an operation id, so a request retried after a dropped connection is not applied twice.
- **Local execution:** the plugins connect outward to the service, so Revit and Rhino are never exposed to the internet.

## How it works

```mermaid
flowchart LR
  subgraph WS[Workstation]
    RV[Revit plugin · C#]
    RH[Rhino 8 plugin · C#]
    UI[Chat UI · React / WebView2]
    OL[Local models · Ollama]
  end

  subgraph CL[Cora cloud]
    API[Agent API · FastAPI]
    AG[Agent loop · plan / execute / verify]
    GW[Worker gateway · WebSocket]
    DB[(Postgres + pgvector)]
  end

  LLM[LLM providers]
  MCP[MCP clients · e.g. Claude Desktop]

  UI --> API
  API --> AG
  AG -->|approval request| UI
  AG --> LLM
  AG --> DB
  AG --> GW
  GW <-->|jobs| RV
  GW <-->|jobs| RH
  AG -.-> OL
  MCP <--> API
```

1. You ask in the chat panel inside Revit or Rhino.
2. The agent picks the right tools for the request and plans the steps.
3. Any step that changes the model pauses for your approval.
4. The job is sent through the gateway to the plugin, which runs it on the open document with the native API.
5. The agent verifies the result and reports back with evidence.

## Tech stack

**Plugins:** C# / .NET (net48, net8, net10), Revit API, RhinoCommon, WPF + WebView2, WiX installer
**Backend:** Python, FastAPI, LangGraph, Postgres (Supabase) with pgvector, WebSockets
**Frontend:** React, TypeScript, Vite
**Integrations:** Model Context Protocol (server and client), OpenAI, Anthropic, Google Gemini, Ollama
**GIS:** GeoPandas, Shapely, pyproj, ezdxf

## Samples

Small, safe examples that show the shape of the integration (not product code):

- [`samples/revit-plugin-sample`](samples/revit-plugin-sample): a minimal Revit external command that creates a wall.
- [`samples/backend-demo`](samples/backend-demo): a minimal FastAPI service that streams agent-style events over SSE.

More on the architecture in [`docs/architecture.md`](docs/architecture.md).

## Screenshots

| | |
|---|---|
| ![Natural language command flow](assets/screenshots/screenshot-01.png) | ![Revit sidebar](assets/screenshots/screenshot-02.png) |
| Natural language command flow | Revit-native sidebar |
| ![Model operations](assets/screenshots/screenshot-03.png) | ![Documentation automation](assets/screenshots/screenshot-04.png) |
| Model operations | Documentation automation |

## About

Built by [Yuri Chamblas](https://yurichamblas.com/), architect and developer, from Santiago, Chile.

- Website: https://www.coraagent.xyz/
- Email: hello@coraagent.xyz

The Cora Agent name and brand are reserved; sample code is MIT licensed. See [`NOTICE`](NOTICE) and [`LICENSE`](LICENSE).
