# Google Agent Mesh

[Google Agent Mesh](https://github.com/google/agentmesh) lets Whisplay reach models, MCP tools, and A2A agents on a Mac or another host. Keep your preferred ASR and TTS providers on the Pi or configure them independently.

| Use case | Whisplay settings | Who manages the conversation |
| --- | --- | --- |
| Run Ollama on a Mac or another workstation | `LLM_SERVER=agent-mesh-inference` | Whisplay keeps the chat history and handles tool calls. |
| Add remote tools to a function-calling model | `AGENT_MESH_MCP_ENABLED=true` | Whisplay registers the configured MCP tools and passes their results to the model. |
| Speak to a remote agent with its own context and tasks | `LLM_SERVER=agent-mesh-a2a` | The remote agent manages context and task execution. |

## Connect the Pi and service host

1. Set up a [private Mesh](https://google.github.io/agentmesh/docs/getting-started/your-own-mesh/) and enroll an `agentmesh-node` on both machines. The examples use Agent Mesh [v0.3.0](https://github.com/google/agentmesh/releases/tag/v0.3.0).
2. Keep the Pi node’s HTTP API on loopback. In the [Mesh policy](https://google.github.io/agentmesh/docs/reference/policy/), grant the service host permission to publish the named services and the Pi permission to call them. Replace the initial development policy’s wildcard grants.
3. Find the publishing peer ID in the Mesh console or through [service discovery](https://google.github.io/agentmesh/docs/reference/node-api/#service-discovery-over-http).
4. Open **Integration & Network → Agent Mesh** in `whisplay configure`. Set `LLM_SERVER` separately under **Core**. Restart the chatbot with its usual launcher after changing the settings.

Shared Pi settings in `.env`

```dotenv
AGENT_MESH_NODE_URL=http://127.0.0.1:8080
AGENT_MESH_TOKEN_PATH=/home/pi/.config/agentmesh/api-token
AGENT_MESH_TIMEOUT_MS=30000
```

Replace the port and token path with those reported by the Pi node. Use its local API token file and give the chatbot user read access. The enrollment token is used when the node joins the Mesh.

## Use Ollama on a Mac or another workstation

Start Ollama on the service host with a model available locally. Add this example to that host’s node configuration and grant the Pi permission to call `inference://workstation-ollama`.

```yaml
version: v1alpha1
services:
  - type: inference
    name: workstation-ollama
    target_url: http://127.0.0.1:11434
```

Set these values on the Pi. The model ID must appear in the Pi node’s `/v1/models` response. `qwen3:1.7b` is an example model used in Mac–Pi testing.

```dotenv
LLM_SERVER=agent-mesh-inference
AGENT_MESH_INFERENCE_MODEL=qwen3:1.7b
# Enable if the model supports function calls and you want tools in this mode.
# AGENT_MESH_INFERENCE_TOOLS=true
```

Whisplay sends chat history and any enabled RAG or memory prompts to the inference backend. Streaming text continues through the usual Whisplay display and TTS pipeline.

## Add an MCP tool

On the service host, run a [Streamable HTTP MCP server](https://google.github.io/agentmesh/docs/guides/exposing-services/) with a read-only `test_echo` tool that accepts one string argument named `text`. Add this entry under the node’s `services` list and grant the Pi permission to call `mcp://test-tools`.

```yaml
  - type: mcp
    name: test-tools
    target_url: http://127.0.0.1:7777/mcp
```

Choose a function-calling LLM. When using Mesh inference, enable `AGENT_MESH_INFERENCE_TOOLS=true` as well. Add the tool on Whisplay:

```dotenv
AGENT_MESH_MCP_ENABLED=true
AGENT_MESH_MCP_PEER_ID=<publishing-node-peer-id>
AGENT_MESH_MCP_SERVICE=test-tools
AGENT_MESH_MCP_TOOLS='[{"name":"test_echo","description":"Echo the supplied text for a connection test","parameters":{"type":"object","properties":{"text":{"type":"string","description":"Text to echo"}},"required":["text"]}}]'
```

The model sees this tool as `mesh_test_echo`. Ask Whisplay to run the echo test with the text “Hello, Whisplay.” The MCP server should receive the call and the model should use the returned text in its reply.

## Talk to an A2A agent

Run an [A2A agent](https://google.github.io/agentmesh/docs/use-cases/chat-a2a/) with a root HTTP endpoint that accepts A2A 0.3 JSON-RPC messages. The Mesh Agent Card endpoint expects the card to list a JSON-RPC interface in `supportedInterfaces`. Add this entry under the publishing node’s `services` list and grant the Pi permission to call `a2a://product-support`.

```yaml
  - type: a2a
    name: product-support
    target_url: http://127.0.0.1:7779/
```

On the Pi, configure the peer and service:

```dotenv
LLM_SERVER=agent-mesh-a2a
AGENT_MESH_A2A_PEER_ID=<publishing-node-peer-id>
AGENT_MESH_A2A_SERVICE=product-support
```

Whisplay sends the current user text and reuses the context ID issued by the agent for follow-ups. It polls running tasks and requests cancellation on interruption or timeout once it has a task ID. The agent decides which tools to use and whether a task can be canceled.

To test context, say “Remember that my test code is Blue Whale.” In the same conversation, ask “What was my test code?” On Whisplay Plus, use the list button next to **Settings** to start another conversation and give it a different code. Switch back and ask for the original code again. Conversations live in memory and are cleared when the chatbot restarts.

## Troubleshooting

- If the Pi cannot find a model, check that Ollama lists that exact model on the service host, that the Mesh service is published, and that the Pi can call it.
- If MCP calls fail, check the peer ID, service name, and that the remote server exposes the tool with the configured argument names.
- If A2A fails at discovery, check that the agent card advertises a JSON-RPC interface and that the publishing peer and service match the configuration.
- Keep the service host awake and both nodes connected during a Mac–Pi test.
