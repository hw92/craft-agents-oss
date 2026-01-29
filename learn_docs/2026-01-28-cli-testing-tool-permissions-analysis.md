# CLI Testing: Tool Permissions and Error Analysis

This document captures learnings from manually testing the Craft Agents CLI and analyzing the errors encountered.

[TOC]



## Test Session Overview

After building a CLI wrapper for the Claude Agent SDK, we tested it with various prompts to understand its behavior.

### Test Environment

```bash
# Run from project root
bun run apps/cli/src/index.ts "prompt here"
```

## Test Results

### Test 1: Tool-Using Query (Failed)

**Prompt**: "What files are in this directory?"

**Result**: HTTP 400 Error

```
Error: Request failed: 400 {"type":"error","error":{"type":"invalid_request_error",...}}
```

**Analysis**: This query requires the agent to use a tool (like `Bash` with `ls` or `Glob`) to list files. The 400 error indicates something went wrong at the API level when trying to execute tools.

### Test 2: Pure Text Query (Succeeded)

**Prompt**: "what is weather in mountain view"

**Result**: Success - Claude responded with a text explanation about not having real-time weather data but provided general climate information.

**Analysis**: This query doesn't require any tools - it's a pure conversational response. The agent handled it correctly.

### Test 3: Follow-up Tool Query (Permission Issue)

When the agent tried to read files, it encountered permission restrictions:

```
Error: User rejected Claude's tool request
```

**Analysis**: The agent has a permission system that restricts file access. Without proper workspace configuration or permission grants, tool usage is blocked.

## Understanding the Errors

### 1. The 400 Error on Tool Queries

**Root Cause**: Tool concurrency or parallel tool calls

The Claude Agent SDK may be attempting to call multiple tools in parallel, and the API is rejecting the request format. Possible causes:

1. **Tool schema mismatch**: The SDK's tool definitions may not match what the API expects
2. **Concurrent tool calls**: Multiple tools called simultaneously causing conflicts
3. **Permission context**: The API may require specific permission headers for tool use
4. **Session state**: First-time tool use may require different initialization

**Key Insight**: Pure text queries work because they bypass the tool system entirely. The moment tools are involved, additional complexity is introduced.

### 2. Permission System Architecture

The Craft Agents application has a multi-layered permission system:

```
┌─────────────────────────────────────────────────────────────┐
│                     User Permission Grant                    │
│  (UI prompt: "Allow Claude to read files?")                 │
├─────────────────────────────────────────────────────────────┤
│                    Workspace Boundaries                      │
│  (Agent can only access files within workspace root)        │
├─────────────────────────────────────────────────────────────┤
│                    Tool-Level Restrictions                   │
│  (--allowedTools flag: "Bash(git:*) Read Edit")            │
├─────────────────────────────────────────────────────────────┤
│                    SDK/API Level Safety                      │
│  (Claude's built-in refusals and safety measures)          │
└─────────────────────────────────────────────────────────────┘
```

**Why Permissions Matter for AI-Native Apps**:

1. **Safety**: Prevents agents from accessing sensitive files or executing dangerous commands
2. **Scope Control**: Limits agent actions to relevant project files
3. **User Trust**: Users need to understand and approve what the agent can do
4. **Audit Trail**: Permission grants create a record of what was allowed

### 3. Tool-Using vs Pure Text Queries

| Aspect | Pure Text | Tool-Using |
|--------|-----------|------------|
| API Call | Simple message | Message + tool definitions |
| Latency | Fast (single round) | Slower (multiple rounds) |
| Error Surface | Small | Large (tool execution can fail) |
| Permissions | None needed | Requires grants |
| State | Stateless | May need session state |

## Implications for Building AI-Native Apps

### 1. Start with Pure Text, Add Tools Incrementally

When building your own AI-native app:

```typescript
// Phase 1: Pure text (works immediately)
const response = await claude.messages.create({
  model: "claude-sonnet-4-5-20250929",
  messages: [{ role: "user", content: "Explain React hooks" }],
});

// Phase 2: Add tools one at a time
const response = await claude.messages.create({
  model: "claude-sonnet-4-5-20250929",
  tools: [readFileTool], // Start with one safe tool
  messages: [...],
});
```

### 2. Design Permission UX Early

Don't bolt on permissions later. Design them from the start:

```typescript
// Permission-aware tool execution
async function executeTool(tool: Tool, args: Args) {
  // 1. Check if permission already granted
  if (!hasPermission(tool, args)) {
    // 2. Request permission from user
    const granted = await requestPermission(tool, args);
    if (!granted) {
      return { error: "Permission denied" };
    }
    // 3. Remember grant for session
    recordPermissionGrant(tool, args);
  }
  // 4. Execute with audit logging
  return await tool.execute(args);
}
```

### 3. Handle Tool Failures Gracefully

Tools will fail. Plan for it:

```typescript
// Graceful degradation pattern
try {
  const files = await listFilesTool.execute(path);
  return formatFileList(files);
} catch (error) {
  // Fall back to text explanation
  return "I wasn't able to list the files. This could be due to permissions " +
         "or the directory not existing. Could you check the path?";
}
```

### 4. Session State Matters

Tool-using conversations need state management:

```typescript
interface AgentSession {
  id: string;
  workspaceRoot: string;
  grantedPermissions: Set<string>;
  conversationHistory: Message[];
  toolExecutionLog: ToolExecution[];
}
```

### 5. Test in Isolation

Before integrating, test each layer:

```bash
# 1. Does the raw API work?
curl -X POST https://api.anthropic.com/v1/messages ...

# 2. Does the SDK work?
node sdk-cli.js -p "test"

# 3. Does the tool work in isolation?
node -e "const tool = require('./tool'); tool.execute({...})"

# 4. Does the full integration work?
your-cli "query that uses the tool"
```

## Lessons Learned

### 1. Pure Text is Your Safety Net

When debugging agent issues, always verify pure text queries work first. This isolates whether the problem is:
- API connectivity (fails even for text)
- Tool system (text works, tools don't)
- Specific tool (some tools work, others don't)

### 2. Permissions Are UX, Not Just Security

Good permission design makes users feel in control:

- **Explicit**: "Allow reading files in /project?"
- **Scoped**: "Allow git commands?" not "Allow everything"
- **Revocable**: "You can change this in settings"
- **Transparent**: "Claude wants to run: ls -la"

### 3. CLI vs GUI Permission Models

| GUI App | CLI App |
|---------|---------|
| Modal dialogs | Interactive prompts |
| Remember in app state | Remember in session file |
| Visual feedback | Text feedback |
| Can show file contents | Must describe actions |

### 4. The "Works in Electron, Fails in CLI" Pattern

Many SDK features assume a rich runtime environment. When building CLI tools:

- Subprocess IPC may fail differently
- Permission systems may not transfer
- Session state may not persist
- Environment variables need explicit passing

## Next Steps for Learning

1. **Trace the 400 error**: Add logging to see the exact request being sent
2. **Study the permission system**: Read `packages/shared/src/agent/permissions.ts`
3. **Build a minimal tool**: Create a single tool and test it end-to-end
4. **Compare with Claude Code**: See how the official CLI handles these cases

## Code Patterns to Study

From the Craft Agents codebase:

```typescript
// packages/shared/src/agent/craft-agent.ts
// - How tools are registered
// - How permissions are checked
// - How tool results are processed

// packages/shared/src/agent/mcp.ts
// - MCP tool integration
// - Tool schema definitions

// apps/electron/src/main/sessions.ts
// - Session management
// - Permission persistence
```

---

*Written by Claude (Opus 4.5) | 2026-01-28 21:45 PST*
