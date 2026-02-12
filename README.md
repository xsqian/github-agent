# github-agent

Details on the **Model Context Protocol (MCP)**.

---

## What is the Model Context Protocol?

The [Model Context Protocol](https://modelcontextprotocol.io) (MCP) is an **open, stateful protocol** that standardizes how Large Language Model (LLM) applications connect to external data sources and tools. It is inspired by the [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) (LSP) and uses **JSON-RPC 2.0** as its message format.

MCP enables applications to:

- Share contextual information with language models  
- Expose tools and capabilities to AI systems  
- Build composable integrations and workflows  

---

## Architecture

MCP uses a **client–host–server** model:

| Role    | Description |
|--------|-------------|
| **Host**  | The main AI application (e.g. Claude Desktop, VS Code, Cursor) that starts connections, enforces security, and handles user consent. |
| **Client** | A connector inside the host that keeps a 1:1 stateful connection with a specific server. |
| **Server** | A local process or remote service that provides context, tools, or prompts. |

---

## Protocol Details

### Base protocol

- **JSON-RPC 2.0** message format  
- **Stateful** connections  
- **Capability negotiation** between server and client  

### Server features

Servers can offer:

- **Resources** — Data and context (files, DB schemas, etc.) for the model or user.  
- **Prompts** — Reusable templates and workflows.  
- **Tools** — Callable functions the model can run.  

### Client features

Clients can offer:

- **Sampling** — Lets servers trigger agentic behavior by requesting LLM completions from the host.  
- **Roots** — Lets servers discover filesystem or URI boundaries they are allowed to use.  
- **Elicitation** — Lets servers ask the user for more information (in later spec versions).  

### Transports

- **STDIO** — For local processes.  
- **Streamable HTTP (SSE)** — For remote services.  

### Utilities

- Configuration  
- Progress tracking  
- Cancellation  
- Error reporting  
- Logging  

---

## Security and trust

MCP allows broad data access and code execution, so security is important:

1. **User consent and control** — Users must explicitly agree to data access and actions; hosts should offer clear UIs for review and approval.  
2. **Data privacy** — Hosts must get explicit consent before sending user data to servers and must not send resource data elsewhere without consent.  
3. **Tool safety** — Tools can run arbitrary code; hosts must get explicit consent before invoking tools, and users should understand what each tool does.  
4. **LLM sampling** — Users must approve sampling requests and control whether sampling happens, the prompt used, and what the server can see.  

Implementors should build clear consent and authorization flows, document security implications, and follow standard security practices.

---

## Specification and versions

- The protocol is defined by TypeScript schemas.  
- **2024-11-05** — Initial stable specification.  
- **2025-11-25** — Newer version with expanded client features (e.g. Elicitation, Roots).  

Official spec: [modelcontextprotocol.io/specification](https://modelcontextprotocol.io/specification/2024-11-05)

---

## Learn more

- [MCP specification (2024-11-05)](https://modelcontextprotocol.io/specification/2024-11-05)  
- [Architecture overview](https://modelcontextprotocol.io/specification/2024-11-05/architecture)  
- [Documentation & getting started](https://modelcontextprotocol.io/docs/getting-started/intro)  
- [MCP registry](https://modelcontextprotocol.io/registry/about)  
- [Community & contributing](https://modelcontextprotocol.io/community/contributing)  
