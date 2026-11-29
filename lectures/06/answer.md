# Lecture 06 answers

## Exercises

<!-- Paste the original [tool call] lines. Leave unfinished steps blank. -->

- Tool name in STEP 1 — glossary_search_glossary
- STEP 2 [tool call]: glossary_search_glossary({'query': '3 levels'})
- STEP 3 [tool call]: fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 [tool call]: aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview features'})
- Observations and questions: I found it interesting that the agent could use three different MCP servers without any changes to its code. Adding the Fetch and AWS Knowledge servers only required updating the configuration file. I also noticed that the input token count increased from 625 when using the Glossary server to 6,260 when all three servers were connected. This made me wonder how the number of available tools affects token consumption, response accuracy, and the model's ability to select the right tool.

## Homework
### Basic

- What you did: I published the existing `get_lecture_summary` function in `app/mcp_server.py` without modifying the agent.
- Results: The agent successfully called `glossary_get_lecture_summary({'lecture': 2})` and returned a summary of Lecture 2. All 21 tests passed in 5.01 seconds.
- Observations and questions: I found it interesting that the agent automatically discovered and used the new tool without requiring any changes to the agent itself.

### Implementation
- What you did: I implemented a custom `make_quiz` tool in `app/tools.py` and published it through the MCP server. The tool validates lecture numbers against the available glossary entries.
- Results: Lecture 1 returned five quiz questions. Lecture 99 returned an error message listing the available lectures: [1, 2, 3, 4, 6]. The trace confirmed that the model received the error and explained it correctly to the user. All 21 tests passed in 4.15 seconds.
- Observations and questions: I noticed that a clear tool error allows the model to respond appropriately without inventing information. Dynamic validation also avoids hardcoding the available lecture numbers.

### Advanced
- What you did: I researched how Model Context Protocol (MCP) servers are configured and managed in Visual Studio Code with GitHub Copilot, an environment I regularly use for software development. I consulted the official Microsoft and GitHub documentation and compared the configuration mechanisms with the implementation used in Lecture 6, particularly the `app/mcp_servers.json` configuration file.

Beyond the basic configuration syntax, I investigated transport mechanisms, configuration scope, tool discovery, authentication, security, portability, and server lifecycle management. I also examined how the three MCP servers used in the exercise (Glossary, Fetch, and AWS Knowledge) could be configured in a different MCP-compatible client without rewriting their implementations.

- Results:

  #### 1. Configuration files and scope
In the Lecture 6 exercise, MCP servers are defined in `app/mcp_servers.json`. This file contains the information required by our Python agent to start local servers or establish connections with remote servers. The configuration belongs to the application itself. In its current form, our exercise uses one project-specific configuration file. Visual Studio Code with the Copilot harness supports two main native configuration locations:

  - Workspace configuration: `.mcp.json`, located
    at the root of the workspace.

  - User configuration: `$COPILOT_HOME/mcp-config.json`,
    which defaults to `~/.copilot/mcp-config.json`
    when `COPILOT_HOME` is not defined.

Workspace configuration can be shared through version control, allowing developers working on the same repository to use consistent MCP server definitions. User configuration is useful for tools that a developer needs across multiple projects on the same host. VS Code also supports an older, editor-managed configuration format through `.vscode/mcp.json` and user-profile `mcp.json` files.

However, the current documentation recommends the native Copilot configuration format for new Copilot integrations. This distinction is important because the two formats are not completely interchangeable.

  #### 2. Configuration structure
Our project's configuration and Copilot's native configuration both organize server definitions under a top-level `mcpServers` object. Each server is identified by a unique name and has its own connection parameters.

  The table summarizes the main differences:

  | Feature | Lecture 6 implementation | VS Code / Copilot |
  |---|---|---|
  | Project configuration | `app/mcp_servers.json` | `.mcp.json` |
  | User configuration | Not implemented in the exercise | `~/.copilot/mcp-config.json` |
  | Root object | `mcpServers` | `mcpServers` |
  | Local executable | `command` | `command` |
  | Command arguments | `args` | `args` |
  | Remote endpoint | `url` | `url` |
  | Transport selection | Inferred from configuration | Explicit `type` field |
  | Tool filtering | Not specified in our configuration | `tools` |
  | Environment variables | Not specified in our configuration | `env` |
  | HTTP headers | Not specified in our configuration | `headers` |
  | Configuration management | Manual JSON editing | JSON editing and graphical interface |

One important difference is that the older VS Code editor-managed format uses `servers` instead of `mcpServers` as its top-level object.

  #### 3. Local MCP servers and stdio transport
In our exercise, the Glossary server is launched using the following configuration:

```json
{
  "command": "uv",
  "args": ["run", "python", "-m", "app.mcp_server"]
}
```

The agent launches the Python server as a subprocess and communicates with it through standard input and standard output (stdio). The server is responsible for exposing the available functions, while the client is responsible for discovering and invoking them.

Copilot uses a similar mechanism, but its configuration explicitly identifies the transport:

```json
{
  "type": "stdio",
  "command": "uv",
  "args": ["run", "python", "-m", "app.mcp_server"],
  "tools": ["*"]
}
```

The `tools` property allows the client to expose either all the tools provided by the server or a selected subset. The same approach can be used for the Fetch server, which is launched through `uvx` rather than directly executing our Python module.

Local execution requires the appropriate runtime and dependencies to be installed in the environment where the agent operates. This means that sharing a configuration file alone does not guarantee that the server will work on another developer's computer.

#### 4. Remote MCP servers and HTTP transport

Remote servers differ from local servers because the client does not need to launch or maintain the server process. In Lecture 6, we connected to the AWS Knowledge MCP server using:

```json
{
  "url": "https://knowledge-mcp.global.api.aws"
}
```

AWS operates the server independently, and our agent establishes a connection to its endpoint. The corresponding Copilot configuration is:

```json
{
  "type": "http",
  "url": "https://knowledge-mcp.global.api.aws",
  "tools": ["*"]
}
```

Copilot also supports legacy SSE connections in supported configuration scopes, although Streamable HTTP is preferred when available.

From an architectural perspective, remote servers allow tool providers to maintain their services independently of the applications that consume them. However, remote connections introduce additional considerations, including network availability, service limits, authentication, latency, and the transmission of tool inputs to external providers.

#### 5. Portability of the Lecture 6 configuration

Based on the documented configuration format, I prepared the following theoretical adaptation of our exercise configuration for Copilot:

```json
{
  "mcpServers": {
    "glossary": {
      "type": "stdio",
      "command": "uv",
      "args": ["run", "python", "-m", "app.mcp_server"],
      "tools": ["*"]
    },
    "fetch": {
      "type": "stdio",
      "command": "uvx",
      "args": ["mcp-server-fetch==2026.11.11", "--no-readability-js"],
      "tools": ["*"]
    },
    "aws": {
      "type": "http",
      "url": "https://knowledge-mcp.global.api.aws",
      "tools": ["*"]
    }
  }
}
```

This configuration could be placed in a workspace-root `.mcp.json` file.

The most significant observation is that the server implementations themselves would not need to be rewritten simply because the client changes. The existing Glossary server could theoretically expose `search_glossary`, `get_lecture_summary`, and the custom `make_quiz` tool to another MCP-compatible application. This demonstrates the architectural value of separating the agent from its tools.

Actual compatibility would still depend on the execution environment, installed dependencies, supported protocol features, and client permissions. I prepared this configuration as a documentation-based comparison and did not execute it in Copilot.

#### 6. Dynamic tool discovery

During the Basic homework, I added `get_lecture_summary` to the MCP server without modifying the agent. During the Implementation homework, I repeated the same process with a custom `make_quiz` function. In both cases, the agent discovered the additional tools and successfully invoked them.

These experiments helped me understand why MCP separates server configuration from individual tool definitions. Instead of manually updating the client every time a new function is introduced, the client can discover the tools published by the server.

Copilot follows the same general principle, while offering additional control over which discovered tools are made available to the agent. In a larger application, limiting the exposed tools could also reduce unnecessary tool definitions in the model's context and make tool selection easier.

Another advantage of dynamic discovery is that the responsibilities of tool developers and agent developers can remain separate. A team maintaining an MCP server can introduce new functionality without requiring every application consuming that server to implement the same changes independently.

#### 7. Authentication and security

The servers used in our exercise did not require additional authentication fields in the configuration. Professional applications, however, frequently need access to protected services such as private repositories, databases, internal documentation, and organizational APIs.

Copilot supports configuration mechanisms for environment variables, HTTP authentication headers, and supported OAuth authorization flows.

Authentication, server trust, and approval of tool calls are separate security concerns. Authentication establishes access to a service. Server trust concerns whether the server itself should be allowed to run. Tool approval controls whether particular actions should be executed.

Credentials should not be hardcoded into configuration files that are committed to version control. Instead, they should be supplied through supported environment variables or secure credential management mechanisms.

From a software engineering perspective, I would apply the principle of least privilege when configuring MCP integrations, particularly when agents interact with services containing sensitive information or tools capable of modifying data.

An agent that only needs to retrieve information from a database, for example, should not automatically receive permission to modify or delete its contents. Restricting access at the tool or service level provides stronger protection than relying exclusively on instructions given to the model.

#### 8. Server management and troubleshooting

Our educational agent provides command-line options such as `--list-tools` and `--trace`. These options allow us to inspect the available tools, their arguments, their returned information, and the model's interaction with them.

VS Code provides additional server management functionality through its graphical interface and Command Palette. Relevant commands include:

- `MCP: Add Server`
- `MCP: List Servers`
- `MCP: Browse MCP Servers`
- `Chat: Open Customizations`

Copilot's server management interface provides controls for starting, stopping, enabling, disabling, and inspecting configured servers. These capabilities are particularly useful when troubleshooting applications that depend on multiple MCP integrations.

Despite the differences in interface, the underlying verification process is similar: confirm that the server starts or connects, inspect the discovered tools, execute a request, and verify the actual tool invocation and result.

This relates directly to the Implementation homework, where I used the trace to confirm that an invalid lecture number was passed to `make_quiz`, that the server returned an appropriate error message, and that the model communicated the error correctly instead of generating unsupported information.

#### 9. Remote development environments

Another relevant aspect is how MCP configuration behaves in remote development environments, including GitHub Codespaces and Dev Containers.

In our exercise, the Glossary and Fetch servers execute inside the Codespace, while the AWS server runs on external infrastructure.

Copilot configurations must also account for the environment in which the agent is running. Local executables, dependencies, environment variables, and filesystem paths must be available in that environment. A user configuration on a personal computer is not necessarily available to a remote Copilot session.

This distinction is important when designing reproducible development environments. A valid MCP configuration may still fail if its runtime dependencies or credentials are missing.

For example, our Glossary server depends on Python, `uv`, the application's source code, and its associated glossary data. Moving the configuration to another environment without these dependencies would prevent the server from functioning, even if the JSON configuration itself were correct.

Version pinning is another important consideration. During the exercise, we specified a particular version of the Fetch MCP server. This helps make the environment more reproducible and reduces the possibility of unexpected behavior caused by future package updates.

#### 10. Architectural conclusions

The Lecture 6 implementation provides a simplified but practical representation of the same architectural principles used by professional AI development tools.

Both approaches separate tool implementation from agent orchestration, support local and remote servers, and rely on a standardized communication protocol. Copilot extends this architecture with broader configuration scopes, security controls, tool filtering, authentication mechanisms, and server management functionality.

Although the configuration formats are similar, MCP standardizes communication between clients and servers rather than requiring every application to use an identical configuration file. This explains why the same MCP server can be compatible with different clients even when their configuration schemas and management interfaces differ.

From a software architecture perspective, this separation also reflects principles such as modularity, separation of concerns, loose coupling, and interface standardization. The client does not need to understand the internal implementation of a tool, provided that the server exposes a compatible interface.

This makes MCP particularly relevant for larger applications in which different teams may be responsible for developing agents, maintaining infrastructure, managing permissions, and implementing business-specific tools.

- Observations and questions:

What I found most interesting was how closely our relatively small Python implementation resembles the underlying architecture of professional AI development environments.

Before this lecture, I primarily thought of AI tools as functions implemented specifically for an individual agent. The exercise demonstrated that tools can instead be treated as independent components with their own interfaces, execution environments, and responsibilities.

I also found the relationship between standardization and implementation flexibility particularly interesting. MCP provides a common communication mechanism, but individual clients still make their own decisions regarding configuration, permissions, authentication, and tool management.

From a software development perspective, this separation could significantly reduce duplicated work. Instead of implementing the same integration independently for several AI applications, a development team could maintain one MCP server and expose its capabilities to multiple clients. However, this also introduces additional questions about compatibility, dependency management, security, and protocol evolution.

One question I would like to investigate further is how different MCP clients behave when connected to the same server. Even if they discover identical tools, differences in model capabilities, instructions, context management, and tool selection strategies may lead to different results.

For example, a future experiment could compare how Gemini and GitHub Copilot use our `make_quiz` tool when presented with both valid and invalid lecture numbers. This could help distinguish the reliability of the MCP communication layer from the reasoning and decision-making capabilities of the model.

I would also be interested in investigating how the number of available MCP tools affects an agent's performance. Connecting additional servers increases the agent's capabilities, but it may also increase context consumption and make tool selection more difficult. Comparing unrestricted tool discovery with a carefully selected subset of tools could provide useful information about the relationship between flexibility, accuracy, and computational cost.

Overall, this lecture helped me understand MCP not only as a mechanism for connecting external tools, but also as an architectural approach for building more modular, maintainable, and interoperable AI systems.

#### References

Official Visual Studio Code documentation:

1. [MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)
2. [Add and use MCP servers in VS Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers)
3. [Manage and troubleshoot MCP servers](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers)
4. [Migrate customizations to the Copilot harness](https://code.visualstudio.com/docs/agent-customization/migrate-customizations)

Official GitHub documentation:

5. [Adding MCP servers for GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers)
6. [GitHub Copilot CLI configuration directory](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference)
