# Per-Agent Memory Isolation

## Problem
In multi-agent OpenClaw setups, all agents share the same `userId` for Mem0
operations. This means Agent A's memories are recalled for Agent B and vice
versa, breaking domain isolation (e.g., a clinic assistant's compliance memories
bleeding into a personal assistant's context).

## Solution
Extract the `agentId` from the session key (`agent:<agentId>:...`) available in
hook context, and use it as the effective `userId` for all Mem0 operations when
the agent is not the default `main` agent.

### Changes
- Added `extractAgentId()` helper to parse agentId from session keys
- Added `effectiveUserId()` that returns per-agent userId (falls back to
  configured `userId` for `main` agent or when no agentId is available)
- Updated `buildAddOptions()` and `buildSearchOptions()` to use `effectiveUserId()`
- Updated `before_agent_start` and `agent_end` hooks to track `currentAgentId`
- Updated `memory_list` tool to use `effectiveUserId()`

### Behavior
- `main` agent: continues using configured `userId` (backward compatible)
- Other agents (e.g., `myka`): automatically use their `agentId` as userId
- Explicit `userId` parameter in tool calls always takes precedence
- All data stays in the same vector store / SQLite DB, logically partitioned
- Migration: query by `user_id` to extract an agent's memories for export

### Zero breaking changes
- Default behavior unchanged for single-agent setups
- Default behavior unchanged for `main` agent in multi-agent setups
- Explicit `userId` overrides still work
