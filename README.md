# MCP-RVE

Runtime security enforcement for local MCP servers.

MCP-RVE is a security gateway for local [Model Context Protocol](https://modelcontextprotocol.io) servers. It combines three controls, configured by a single YAML policy:

- **Gateway**: checks every tool call against the policy
- **Monitoring**: records the server's system calls with `strace`
- **Sandbox**: confines the server with Bubblewrap

## Setup

Requires Python 3.12+ and [uv](https://docs.astral.sh/uv/). The sandbox and monitoring need Linux.

```bash
uv sync
uv run pytest
```