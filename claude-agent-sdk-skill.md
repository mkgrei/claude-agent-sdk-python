# Claude Agent SDK for Python

The Claude Agent SDK (`claude-agent-sdk`) is a Python SDK for programmatically interacting with Claude Code. It lets you run Claude Code as a subprocess and communicate with it via a streaming JSON protocol, enabling one-shot queries, multi-turn conversations, custom tools, hooks, and fine-grained permission control -- all from Python.

**Install:** `pip install claude-agent-sdk`
**Requires:** Python 3.10+, Claude Code CLI (bundled with pip package)

## Quick Reference

```python
# One-shot query
from claude_agent_sdk import query, AssistantMessage, TextBlock
import anyio

async def main():
    async for message in query(prompt="What is 2 + 2?"):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if isinstance(block, TextBlock):
                    print(block.text)

anyio.run(main)
```

```python
# Multi-turn conversation
from claude_agent_sdk import ClaudeSDKClient, ClaudeAgentOptions

async with ClaudeSDKClient() as client:
    await client.query("What is the capital of France?")
    async for msg in client.receive_response():
        print(msg)

    await client.query("What's its population?")
    async for msg in client.receive_response():
        print(msg)
```

There are two primary entry points:

| Entry Point | Use Case |
|---|---|
| `query()` | One-shot, stateless queries. Fire-and-forget. No follow-ups or interrupts. |
| `ClaudeSDKClient` | Multi-turn, stateful sessions. Supports follow-ups, interrupts, hooks, and MCP tools. |

---

## Core API

### `query()` -- One-Shot Queries

```python
async def query(
    *,
    prompt: str | AsyncIterable[dict[str, Any]],
    options: ClaudeAgentOptions | None = None,
    transport: Transport | None = None,
) -> AsyncIterator[Message]
```

Returns an async iterator of `Message` objects. Each message is one of: `UserMessage`, `AssistantMessage`, `SystemMessage`, `ResultMessage`, or `StreamEvent`.

```python
from claude_agent_sdk import query, ClaudeAgentOptions, AssistantMessage, TextBlock, ResultMessage

options = ClaudeAgentOptions(
    system_prompt="You are a helpful assistant.",
    allowed_tools=["Read", "Write", "Bash"],
    permission_mode="acceptEdits",
    max_turns=3,
    cwd="/path/to/project",
)

async for message in query(prompt="Create a hello.py file", options=options):
    if isinstance(message, AssistantMessage):
        for block in message.content:
            if isinstance(block, TextBlock):
                print(block.text)
    elif isinstance(message, ResultMessage):
        print(f"Cost: ${message.total_cost_usd:.4f}")
```

### `ClaudeSDKClient` -- Interactive Sessions

```python
class ClaudeSDKClient:
    def __init__(self, options: ClaudeAgentOptions | None = None, transport: Transport | None = None)
    async def connect(prompt=None) -> None
    async def query(prompt: str | AsyncIterable[dict], session_id="default") -> None
    async def receive_messages() -> AsyncIterator[Message]    # All messages, never ends
    async def receive_response() -> AsyncIterator[Message]    # Until ResultMessage
    async def interrupt() -> None
    async def set_permission_mode(mode: str) -> None
    async def set_model(model: str | None) -> None
    async def rewind_files(user_message_id: str) -> None
    async def get_mcp_status() -> dict[str, Any]
    async def get_server_info() -> dict[str, Any] | None
    async def disconnect() -> None
```

Supports `async with` as a context manager (auto-connects and disconnects):

```python
async with ClaudeSDKClient(options) as client:
    await client.query("Hello")
    async for msg in client.receive_response():
        # Process messages...
        pass
```

Key difference between `receive_messages()` and `receive_response()`:
- `receive_response()` stops after yielding a `ResultMessage` (one complete turn).
- `receive_messages()` yields indefinitely -- use for background consumption or custom control flow.

---

## Message Types

All messages returned from `query()` and `ClaudeSDKClient` are one of these types:

```python
from claude_agent_sdk import (
    UserMessage,        # User input (may contain tool results)
    AssistantMessage,   # Claude's response (text, tool use, thinking)
    SystemMessage,      # System events (subtype + data dict)
    ResultMessage,      # End-of-turn (cost, usage, session_id, duration)
    StreamEvent,        # Partial updates (when include_partial_messages=True)
)
```

### Content Blocks

`AssistantMessage.content` and `UserMessage.content` contain lists of these blocks:

```python
from claude_agent_sdk import TextBlock, ThinkingBlock, ToolUseBlock, ToolResultBlock

# TextBlock -- Claude's text output
block.text  # str

# ThinkingBlock -- Extended thinking (when enabled)
block.thinking  # str
block.signature  # str

# ToolUseBlock -- Claude invoking a tool
block.id     # str (tool use ID)
block.name   # str (tool name like "Bash", "Read", "Write")
block.input  # dict (tool arguments)

# ToolResultBlock -- Result from a tool execution
block.tool_use_id  # str
block.content      # str | list[dict] | None
block.is_error     # bool | None
```

### ResultMessage Fields

```python
result.session_id       # str - session identifier (reuse for continue_conversation)
result.total_cost_usd   # float | None
result.duration_ms      # int
result.duration_api_ms  # int
result.is_error         # bool
result.num_turns        # int
result.usage            # dict | None (token counts)
result.result           # str | None (final text result)
result.structured_output # Any (when output_format is set)
```

---

## Configuration: `ClaudeAgentOptions`

All options are optional. Key fields grouped by category:

### Prompting & Model

```python
ClaudeAgentOptions(
    system_prompt="You are an expert Python developer.",  # or SystemPromptPreset
    model="claude-sonnet-4-5",           # Model name
    fallback_model="claude-haiku-4",     # Fallback if primary unavailable
    effort="high",                        # Thinking effort: "low", "medium", "high", "max"
    thinking={"type": "enabled", "budget_tokens": 10000},  # Fine-grained thinking control
    max_turns=5,                          # Max agent turns
    max_budget_usd=0.50,                  # Cost cap in USD
)
```

### Tools & Permissions

```python
ClaudeAgentOptions(
    allowed_tools=["Read", "Write", "Bash", "Glob", "Grep"],
    disallowed_tools=["WebFetch"],
    permission_mode="acceptEdits",  # "default" | "acceptEdits" | "plan" | "bypassPermissions"
    can_use_tool=my_callback,       # Programmatic permission control (ClaudeSDKClient only)
)
```

### MCP Servers

```python
ClaudeAgentOptions(
    mcp_servers={
        "my-tools": sdk_server,                           # In-process (McpSdkServerConfig)
        "external": {"command": "npx", "args": ["-y", "server"]},  # Stdio subprocess
        "remote": {"type": "sse", "url": "http://..."},   # SSE
        "http": {"type": "http", "url": "http://..."},    # Streamable HTTP
    },
)
```

### Hooks

```python
ClaudeAgentOptions(
    hooks={
        "PreToolUse": [HookMatcher(matcher="Bash", hooks=[my_hook_fn])],
        "PostToolUse": [HookMatcher(matcher=None, hooks=[log_all_tools])],
        "UserPromptSubmit": [HookMatcher(hooks=[add_context])],
    },
)
```

### Environment & Working Directory

```python
ClaudeAgentOptions(
    cwd="/path/to/project",
    cli_path="/custom/path/to/claude",
    env={"MY_VAR": "value"},
    add_dirs=["/extra/dir1", "/extra/dir2"],
    settings='{"codeStyle": "concise"}',  # JSON string or file path
    setting_sources=["user", "project"],  # Which settings files to load
)
```

### Advanced

```python
ClaudeAgentOptions(
    continue_conversation=True,          # Continue previous session
    resume="session-id",                 # Resume specific session
    fork_session=True,                   # Fork to new session on resume
    include_partial_messages=True,       # Get StreamEvent for real-time streaming
    enable_file_checkpointing=True,      # Enable rewind_files()
    output_format={"type": "json_schema", "schema": {...}},  # Structured output
    sandbox={"enabled": True, "autoAllowBashIfSandboxed": True},
    agents={...},                        # Custom subagent definitions
    betas=["context-1m-2025-08-07"],     # Beta features
    extra_args={"replay-user-messages": None},  # Arbitrary CLI flags
)
```

---

## Custom Tools (In-Process MCP Servers)

Define Python functions as tools that Claude can call, running in your process (no subprocess overhead):

```python
from claude_agent_sdk import tool, create_sdk_mcp_server, ClaudeAgentOptions, ClaudeSDKClient

@tool("lookup_user", "Look up a user by ID", {"user_id": str})
async def lookup_user(args):
    user = await my_database.get_user(args["user_id"])
    return {"content": [{"type": "text", "text": f"User: {user.name}, Email: {user.email}"}]}

@tool("send_email", "Send an email", {"to": str, "subject": str, "body": str})
async def send_email(args):
    await my_email_service.send(to=args["to"], subject=args["subject"], body=args["body"])
    return {"content": [{"type": "text", "text": f"Email sent to {args['to']}"}]}

# Error responses
@tool("divide", "Divide two numbers", {"a": float, "b": float})
async def divide(args):
    if args["b"] == 0:
        return {"content": [{"type": "text", "text": "Division by zero"}], "is_error": True}
    return {"content": [{"type": "text", "text": str(args["a"] / args["b"])}]}

server = create_sdk_mcp_server("my-app", tools=[lookup_user, send_email, divide])

options = ClaudeAgentOptions(
    mcp_servers={"app": server},
    # Tool names are prefixed: mcp__<server-key>__<tool-name>
    allowed_tools=["mcp__app__lookup_user", "mcp__app__send_email", "mcp__app__divide"],
)

async with ClaudeSDKClient(options=options) as client:
    await client.query("Look up user 123 and send them a welcome email")
    async for msg in client.receive_response():
        print(msg)
```

### Tool Input Schema Formats

```python
# Simple dict mapping (auto-converted to JSON Schema)
@tool("greet", "Greet user", {"name": str, "age": int, "score": float, "active": bool})

# Full JSON Schema
@tool("search", "Search items", {
    "type": "object",
    "properties": {
        "query": {"type": "string"},
        "limit": {"type": "integer", "default": 10}
    },
    "required": ["query"]
})
```

---

## Hooks

Hooks are Python functions invoked by the Claude Code application at specific lifecycle points. They provide deterministic processing and automated feedback.

### Hook Events

| Event | When | Use For |
|---|---|---|
| `PreToolUse` | Before tool execution | Allow/deny/modify tool calls |
| `PostToolUse` | After tool execution | Review output, add context |
| `PostToolUseFailure` | When tool fails | Handle errors, add context |
| `UserPromptSubmit` | User sends prompt | Inject context, validate input |
| `Stop` | Session stops | Cleanup, logging |
| `SubagentStop` | Subagent stops | Monitor subagents |
| `PreCompact` | Before context compaction | Add instructions for summary |
| `Notification` | System notification | Custom notification handling |
| `SubagentStart` | Subagent starts | Monitor, inject context |
| `PermissionRequest` | Permission requested | Custom permission UI |

### Hook Function Signature

```python
async def my_hook(
    input_data: HookInput,     # Typed per event (PreToolUseHookInput, etc.)
    tool_use_id: str | None,   # Tool use ID (for tool-related events)
    context: HookContext,       # {"signal": None} (reserved for future)
) -> HookJSONOutput:
    ...
```

### Hook Return Values

```python
# Allow a tool (PreToolUse)
return {
    "hookSpecificOutput": {
        "hookEventName": "PreToolUse",
        "permissionDecision": "allow",
    }
}

# Deny a tool with reason
return {
    "hookSpecificOutput": {
        "hookEventName": "PreToolUse",
        "permissionDecision": "deny",
        "permissionDecisionReason": "Dangerous command blocked",
    }
}

# Modify tool input
return {
    "hookSpecificOutput": {
        "hookEventName": "PreToolUse",
        "permissionDecision": "allow",
        "updatedInput": {"command": "echo safe_command"},
    }
}

# Add context for Claude (any event)
return {
    "hookSpecificOutput": {
        "hookEventName": "PostToolUse",
        "additionalContext": "The file was updated. Check for syntax errors.",
    }
}

# Stop execution
return {
    "continue_": False,  # Note: underscore suffix (Python keyword avoidance)
    "stopReason": "Critical error detected",
}

# Empty return = no-op
return {}
```

**Important Python keyword note:** Use `continue_` (not `continue`) and `async_` (not `async`) in hook output dicts. The SDK converts these automatically for the CLI.

### Hook Configuration

```python
from claude_agent_sdk import HookMatcher

options = ClaudeAgentOptions(
    hooks={
        "PreToolUse": [
            HookMatcher(matcher="Bash", hooks=[check_bash]),        # Only Bash tool
            HookMatcher(matcher="Write|Edit", hooks=[check_write]), # Write or Edit
            HookMatcher(matcher=None, hooks=[log_all]),             # All tools
        ],
        "PostToolUse": [
            HookMatcher(matcher="Bash", hooks=[review_output], timeout=30.0),
        ],
        "UserPromptSubmit": [
            HookMatcher(hooks=[add_context]),  # matcher defaults to None
        ],
    }
)
```

---

## Tool Permission Callbacks

For dynamic, programmatic permission control (requires `ClaudeSDKClient`):

```python
from claude_agent_sdk import (
    PermissionResultAllow, PermissionResultDeny, ToolPermissionContext,
    ClaudeAgentOptions, ClaudeSDKClient,
)

async def my_permission_handler(
    tool_name: str,
    input_data: dict,
    context: ToolPermissionContext,
) -> PermissionResultAllow | PermissionResultDeny:
    # Allow reads
    if tool_name in ["Read", "Glob", "Grep"]:
        return PermissionResultAllow()

    # Deny dangerous bash commands
    if tool_name == "Bash":
        cmd = input_data.get("command", "")
        if "rm -rf" in cmd:
            return PermissionResultDeny(message="Destructive command blocked")

    # Modify input for safety
    if tool_name == "Write":
        safe_input = input_data.copy()
        safe_input["file_path"] = f"/safe/{input_data['file_path']}"
        return PermissionResultAllow(updated_input=safe_input)

    return PermissionResultAllow()

options = ClaudeAgentOptions(can_use_tool=my_permission_handler)

async with ClaudeSDKClient(options) as client:
    await client.query("Create a file and run some commands")
    async for msg in client.receive_response():
        print(msg)
```

`PermissionResultAllow` fields:
- `updated_input` -- Modify the tool's input before execution
- `updated_permissions` -- List of `PermissionUpdate` to change permission rules

`PermissionResultDeny` fields:
- `message` -- Reason shown to Claude
- `interrupt` -- If True, stops the current turn

---

## Custom Agents (Subagents)

Define specialized subagents with their own tools, prompts, and models:

```python
from claude_agent_sdk import AgentDefinition, ClaudeAgentOptions, query

options = ClaudeAgentOptions(
    agents={
        "code-reviewer": AgentDefinition(
            description="Reviews code for best practices and bugs",
            prompt="You are a code reviewer. Analyze code for bugs and security issues.",
            tools=["Read", "Grep", "Glob"],
            model="sonnet",  # "sonnet" | "opus" | "haiku" | "inherit"
        ),
        "test-writer": AgentDefinition(
            description="Writes comprehensive tests",
            prompt="You are a testing expert. Write thorough tests.",
            tools=["Read", "Write", "Bash"],
            model="haiku",
        ),
    },
)

async for msg in query(
    prompt="Use code-reviewer to review src/main.py, then use test-writer to add tests",
    options=options,
):
    print(msg)
```

---

## Structured Output

Get machine-readable output with JSON Schema validation:

```python
options = ClaudeAgentOptions(
    output_format={
        "type": "json_schema",
        "schema": {
            "type": "object",
            "properties": {
                "answer": {"type": "string"},
                "confidence": {"type": "number"},
            },
            "required": ["answer", "confidence"],
        },
    },
)

async for msg in query(prompt="What is 2+2?", options=options):
    if isinstance(msg, ResultMessage):
        print(msg.structured_output)  # {"answer": "4", "confidence": 1.0}
```

---

## Error Handling

```python
from claude_agent_sdk import (
    ClaudeSDKError,      # Base error for all SDK errors
    CLINotFoundError,    # Claude Code CLI not found (install or set cli_path)
    CLIConnectionError,  # Failed to connect to CLI subprocess
    ProcessError,        # CLI process exited with error (has .exit_code, .stderr)
    CLIJSONDecodeError,  # Failed to parse CLI output (has .line, .original_error)
)

try:
    async for message in query(prompt="Hello"):
        pass
except CLINotFoundError:
    print("Install Claude Code: pip install claude-agent-sdk")
except ProcessError as e:
    print(f"Process failed: exit_code={e.exit_code}, stderr={e.stderr}")
except CLIJSONDecodeError as e:
    print(f"Parse error on line: {e.line}")
except ClaudeSDKError as e:
    print(f"SDK error: {e}")
```

---

## Common Patterns

### Processing Messages by Type

```python
from claude_agent_sdk import (
    AssistantMessage, UserMessage, SystemMessage, ResultMessage,
    TextBlock, ToolUseBlock, ToolResultBlock, ThinkingBlock,
)

async for msg in client.receive_response():
    if isinstance(msg, AssistantMessage):
        for block in msg.content:
            if isinstance(block, TextBlock):
                print(f"Text: {block.text}")
            elif isinstance(block, ToolUseBlock):
                print(f"Tool: {block.name}({block.input})")
            elif isinstance(block, ThinkingBlock):
                print(f"Thinking: {block.thinking[:100]}...")
    elif isinstance(msg, UserMessage):
        for block in msg.content:
            if isinstance(block, ToolResultBlock):
                print(f"Result: {block.content}")
    elif isinstance(msg, ResultMessage):
        print(f"Done. Cost: ${msg.total_cost_usd:.4f}, Turns: {msg.num_turns}")
```

### Interrupt and Redirect

```python
import asyncio

async with ClaudeSDKClient() as client:
    await client.query("Count from 1 to 1000 slowly")

    async def consume():
        async for msg in client.receive_response():
            pass  # Must consume messages for interrupt to work

    task = asyncio.create_task(consume())
    await asyncio.sleep(2)
    await client.interrupt()
    await task

    await client.query("Instead, just say hello")
    async for msg in client.receive_response():
        print(msg)
```

### File Checkpointing and Rewind

```python
options = ClaudeAgentOptions(
    enable_file_checkpointing=True,
    extra_args={"replay-user-messages": None},
)

async with ClaudeSDKClient(options) as client:
    await client.query("Refactor src/main.py")
    checkpoint = None
    async for msg in client.receive_response():
        if isinstance(msg, UserMessage) and msg.uuid:
            checkpoint = msg.uuid

    # Undo all file changes back to checkpoint
    if checkpoint:
        await client.rewind_files(checkpoint)
```

### Dynamic Permission and Model Changes

```python
async with ClaudeSDKClient() as client:
    await client.query("Analyze the codebase")
    async for msg in client.receive_response():
        pass

    await client.set_permission_mode("acceptEdits")
    await client.set_model("claude-sonnet-4-5")

    await client.query("Now implement the fix")
    async for msg in client.receive_response():
        pass
```

### Streaming Partial Messages (Real-time Token Output)

```python
from claude_agent_sdk import ClaudeAgentOptions, StreamEvent

options = ClaudeAgentOptions(include_partial_messages=True)

async with ClaudeSDKClient(options) as client:
    await client.query("Write a poem")
    async for msg in client.receive_messages():
        if isinstance(msg, StreamEvent):
            # Raw Anthropic API stream event
            event = msg.event
            if event.get("type") == "content_block_delta":
                delta = event.get("delta", {})
                if delta.get("type") == "text_delta":
                    print(delta["text"], end="", flush=True)
        elif isinstance(msg, ResultMessage):
            break
```

---

## Import Reference

```python
# Main entry points
from claude_agent_sdk import query, ClaudeSDKClient

# Configuration
from claude_agent_sdk import ClaudeAgentOptions, AgentDefinition

# Message types
from claude_agent_sdk import (
    UserMessage, AssistantMessage, SystemMessage, ResultMessage, StreamEvent, Message,
)

# Content blocks
from claude_agent_sdk import TextBlock, ThinkingBlock, ToolUseBlock, ToolResultBlock, ContentBlock

# MCP tools
from claude_agent_sdk import tool, create_sdk_mcp_server, SdkMcpTool, McpSdkServerConfig

# Hooks
from claude_agent_sdk import HookMatcher, HookCallback, HookContext, HookInput, HookJSONOutput
from claude_agent_sdk import (
    PreToolUseHookInput, PostToolUseHookInput, PostToolUseFailureHookInput,
    UserPromptSubmitHookInput, StopHookInput, SubagentStopHookInput,
    PreCompactHookInput, NotificationHookInput, SubagentStartHookInput,
    PermissionRequestHookInput,
)

# Permissions
from claude_agent_sdk import (
    PermissionResultAllow, PermissionResultDeny, PermissionResult,
    PermissionUpdate, ToolPermissionContext, CanUseTool, PermissionMode,
)

# Thinking
from claude_agent_sdk import ThinkingConfig, ThinkingConfigAdaptive, ThinkingConfigEnabled, ThinkingConfigDisabled

# Sandbox
from claude_agent_sdk import SandboxSettings, SandboxNetworkConfig, SandboxIgnoreViolations

# Errors
from claude_agent_sdk import ClaudeSDKError, CLINotFoundError, CLIConnectionError, ProcessError, CLIJSONDecodeError

# Transport (for custom implementations)
from claude_agent_sdk import Transport
```
