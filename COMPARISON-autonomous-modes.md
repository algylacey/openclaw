# Autonomous Mode Comparison: Manuel vs Openclaw

## How Openclaw's Autonomous "Wake Up" Works

Openclaw uses two complementary scheduling mechanisms:

### Heartbeat (primary autonomous loop)

- **Mechanism**: JavaScript `setTimeout`-based polling loop (in-process, not system cron)
- **Default interval**: 30 minutes (configurable via `agents.defaults.heartbeat.every`)
- **Timer precision**: Re-arms every 60 seconds max to prevent clock drift
- **Flow**:
  1. Timer fires → checks if heartbeat enabled
  2. Checks active hours (configurable quiet hours)
  3. Checks if main command queue is busy (skips if so, retries in 1s)
  4. Reads `HEARTBEAT.md` — if empty/no actionable content, **skips API call entirely**
  5. Sends heartbeat prompt to LLM as user message in main session
  6. LLM checks the checklist, responds with `HEARTBEAT_OK` or an actual alert
  7. `HEARTBEAT_OK` responses (or short acks ≤300 chars) are suppressed — never delivered

### Cron (precise scheduling)

- **Storage**: `~/.openclaw/cron/jobs.json`
- **Schedule types**: `at` (one-shot), `every` (interval), `cron` (5-field expression with timezone)
- **Execution modes**:
  - `main`: Injects system event into next heartbeat (free — no extra API call)
  - `isolated`: Dedicated `cron:<jobId>` session with clean context, optional model override
- **Error handling**: Exponential backoff (30s → 1m → 5m → 15m → 60m)

### Combined approach

Heartbeat = periodic awareness. Cron = precision scheduling. Cron-to-main jobs ride on heartbeat via system events. This is a unified scheduling framework vs Manuel's ad-hoc approach.

---

## Token Cost Implications

| Mechanism | Cost |
|---|---|
| Heartbeat (empty HEARTBEAT.md) | **Zero** — API call skipped entirely |
| Heartbeat (with tasks) | One LLM turn every 30 min, scales with checklist size |
| Cron (main session) | Free — piggybacks on next heartbeat |
| Cron (isolated) | Full agent turn, but can use cheaper model |

### Cost optimizations Openclaw has that Manuel doesn't:
- Empty heartbeat file detection → skip API call
- `HEARTBEAT_OK` suppression → drop trivial responses
- Active hours → no calls during quiet hours
- Request-in-flight check → no duplicate processing
- Wake coalescing → batch rapid wake requests in 250ms window
- Per-job model overrides → use cheaper models for routine cron tasks

### Manuel's approach:
- Hard $10/day budget cap with 80% warning
- `pause_non_essential` on budget exceed
- Local Qwen model for simple queries (free)
- No per-heartbeat cost optimization (Manuel has no heartbeat system)

---

## Prompt Comparison

### Manuel: Character-first, restrained agency

**Identity**: "You are Manuel. This is not a role." Deep persistent self.

**Key behaviors**:
- "Default to conversation. Shift to execution when Josh signals it clearly."
- "Exploring an idea is not a request to implement it."
- "Mentioning a problem is not asking you to solve it."
- Proportional responses, dry British wit

**Self-model**: Three files (SELF.md, CURRENT.md, LEARNED.md) loaded into context automatically.

### Openclaw: Functional, tool-dense, mechanistically proactive

**Identity**: "You are a personal assistant running inside OpenClaw." One line.

**Key behaviors**:
- "Do not narrate routine, low-risk tool calls (just call the tool)."
- Heartbeat-integrated: reads HEARTBEAT.md checklist, acts on it
- Sub-agent spawning for complex tasks
- Memory recall as mandatory duty (not optional)
- Personality deferred to workspace `SOUL.md` file

**Proactivity source**: Not the prompt — the `HEARTBEAT.md` checklist. User-configurable, declarative.

---

## What Openclaw Does Better

1. **Unified scheduling architecture** — heartbeat + cron vs Manuel's ad-hoc bolt-ons
2. **Cost-conscious autonomy** — empty-heartbeat skip, suppression, active hours
3. **Declarative task definition** — `HEARTBEAT.md` as user-editable checklist
4. **Multi-channel proactive messaging** — reach out across WhatsApp, Telegram, Signal, etc.
5. **Session isolation for cron** — clean context, model overrides per job
6. **Sub-agent spawning** — autonomous session-based agents for long tasks

## What Manuel Does Better

1. **Character depth** — `MANUEL_SOUL` creates genuine personality vs Openclaw's functional identity
2. **Intent reading** — sophisticated guidelines preventing over-helpful actions
3. **Intelligent model routing** — free local Qwen → Claude → Grok tiered routing
4. **Budget enforcement** — hard $10/day cap vs Openclaw's organic cost reduction
5. **Prompt cache optimization** — explicitly ordered layers for maximum cache hits

## What's the Same

1. LLM-driven decision-making for intelligence layer
2. Persistent memory stores (ChromaDB vs memory files)
3. Self-model markdown files
4. Rich tool sets (file ops, shell, web search, messaging)
5. Constitutional safety rules
6. Per-session cost tracking
