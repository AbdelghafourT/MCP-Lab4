# Lab 4 - Model Context Protocol (MCP)

This Python lab demonstrates how to connect LangChain agents to Model Context
Protocol (MCP) servers using local `stdio` and `streamable-http` transports.

## Project files

- `mcp_local_server.py`: local MCP server exposing a Tavily search tool, a
  GitHub resource, and a prompt.
- `agentMCP.py`: LangChain agent connected to the local MCP server.
- `agentMCPTime.py`: agent connected to the MCP time server.
- `mcp_http_server.py`: standalone example of an HTTP MCP travel server.
- `agentMCPDistant.py`: starts the travel server locally and connects to it
  through HTTP.
- `pyproject.toml`: project metadata and Python dependencies.

## Requirements

- Python 3.10 or newer
- [uv](https://docs.astral.sh/uv/)
- [Ollama](https://ollama.com/) running locally
- The Ollama model `llama3.2:3b`
- A [Tavily](https://tavily.com/) API key for the local-server example

## Setup

1. Install `uv` if it is not already available:

   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

   Restart the terminal after installation if the `uv` command is not found.

2. Install the project dependencies:

   ```powershell
   uv sync
   ```

3. Install the time MCP server used by `agentMCPTime.py`:

   ```powershell
   uv pip install mcp-server-time
   ```

4. Download the Ollama model and make sure Ollama is running:

   ```powershell
   ollama pull llama3.2:3b
   ```

5. Create a `.env` file in the project root when running `agentMCP.py`:

   ```env
   TAVILY_API_KEY=your_tavily_api_key
   ```

## Run the examples

Run the local MCP server agent:

```powershell
uv run python agentMCP.py
```

Run the time-server agent:

```powershell
uv run python agentMCPTime.py
```

Run the HTTP MCP example (the server starts automatically):

```powershell
uv run python agentMCPDistant.py
```

To run only the standalone HTTP server:

```powershell
uv run python mcp_http_server.py
```

It listens at `http://127.0.0.1:8000/mcp` by default. Stop a running example
with `Ctrl+C`.

## Notes

- The scripts send real requests to Ollama, and `agentMCP.py` also uses Tavily
  and downloads a GitHub resource.
- The travel-server data in the HTTP example is static demonstration data.
