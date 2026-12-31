# RFC · Subscription-only routing for delegated tasks

**Draft for architecture review · Phase 1 · No runtime changes**

[Discovery report and current sequence diagrams](./delegation-today.md) · [Source baseline](https://github.com/MiguelChan/t3code-experiments/tree/c351a334918fcec901ed1f81b34dd71f8a9a0bd3)

## Decision requested

Should T3 choose a local child from a project-approved set of Claude Code, Codex and Antigravity subscriptions, and refuse to start when it cannot prove that billing stays within the subscription?

I recommend **yes, with automatic selection off by default and every driver initially ineligible**. First demonstrate one provider path that can enforce the guarantee. If none can, ship no automatic execution. A useful quota display is still possible, but calling a route subscription-only would be misleading.

A user who opts in accepts more refusals, especially after account changes, offline periods and stale probes. A queued child may fail before its first turn. That is preferable to trying a different credential, spending purchased credits or silently switching after work begins. The default path gains no provider probes or model calls.

## Scope and authority

The first unit of work is a new, local, app-owned `delegate_task`. T3 already has the commands, receipts, projections, launch queue and adapters. Add one pure selection function alongside the [MCP resolver](../../apps/server/src/mcp/OrchestratorMcpService.ts#L2324-L2502), plus checks where the server admits and executes work. Do not add another scheduler, model-based classifier or provider registry.

- **The host owns consent.** Use a project-scoped policy in existing server settings. Absent means legacy behavior, with no new billing guarantee. When enabled, it applies to every local delegation in the project, including explicit targets and descendants. A model cannot request a weaker mode. Require an explicit approved set of instance/model pairs and project consent to share tasks and repository access with them. Treat invalid policy or failed settings reads as refusal.
- **The caller supplies constraints.** Use existing typed fields. Explicit instance, driver, model, options, isolation and permissions constrain selection. Never substitute a different requested instance or model. A driver alone permits its approved instances. A model without a driver or instance stays on the inherited instance to avoid matching an unrelated provider's alias. Options alone constrain the inherited selection. An empty target or local project marker alone allows automatic choice. A conflicting pair fails. Missing role means `general`.
- **The boundary is explicit.** For enabled projects refuse a remote target before [remote launch](../../apps/server/src/peer/RemoteDelegation.ts#L380-L449). Keep existing peer behavior outside this policy. No automatic provider switch, parent migration, top-level thread routing, scheduled-task routing, new worktree logic or fallback through `create_threads`. No new paid calls for classification, summarization, probes or retries.
- **Native tools are outside the MCP selector.** Instructions alone cannot stop native starts. A managed child must run with native delegation disabled by an enforceable adapter control or with the same verified no-spend constraint covering every nested call. Otherwise exclude that route. An existing parent's own native work, shell commands and independently launched threads are outside this guarantee. Do not describe it as a server-wide spending cap. Broader coverage requires controls on those entry points.

A project policy authorizes automatic selection only within its approved pool. The selector cannot interpret a user preference buried in task prose. Keep the instruction to encode a named provider in `target`. Do not reinterpret a missing target as consent on a legacy project.

**Enforce the policy below MCP too.** The [V2 wire command](../../packages/contracts/src/orchestrationV2.ts#L4241-L4257) already accepts a resolved model. [WebSocket dispatch](../../apps/server/src/ws.ts#L3292-L3330) passes user commands through [ThreadMessageIntake](../../apps/server/src/orchestration-v2/ThreadMessageIntake.ts#L237-L241). Require the same project guard at `ThreadManagementService.dispatch`. Treat a direct client selection as a hard pin, validate it server-side or reject it, and never trust caller-supplied billing or policy fields. Keep the routing decision in a server-only command extension. This preserves the public command shape and closes the alternate entry point.

## Proposed path

```mermaid
flowchart TD
    A[Authorized delegation] --> B{Existing local receipt?}
    B -->|Yes| C[Validate ownership and replay committed events]
    B -->|No| D[Read project policy and target scope]
    D -->|Legacy| E[Existing resolver and dispatch]
    D -->|Managed remote| F[Refuse before forwarding]
    D -->|Managed local| G[Snapshot approved pairs and effective settings]
    G --> H[Filter and rank using one clock reading]
    H -->|No eligible pair| I[Return bounded reasons without creating work]
    H -->|Winner| J[Validate exact target and dispatch once]
    J --> K[Commit selection and policy marker with task and run]
    K --> L[Existing workspace preparation and launch admission]
    L --> M{Same route still safe?}
    M -->|No| N[Fail the existing run without sending]
    M -->|Yes| O[Start constrained provider session]
```

The diagram shows the local receipt path. Identify the environment before interpreting keys. Legacy remote keys remain separate. A remote request cannot replay a local command, and a policy change cannot convert a previously forbidden remote call into an implicit local retry.

### 1. Collect once, decide without effects

The Effect boundary reads server settings, caller limits, project and cwd, parent selection, [provider snapshots](../../apps/server/src/provider/ProviderRegistry.ts), live [instance bindings](../../apps/server/src/provider/ProviderInstanceRegistry.ts), [adapter metadata](../../apps/server/src/orchestration-v2/ProviderAdapterRegistry.ts#L159-L177) and existing usage observations. Capture `Clock.currentTimeMillis` once for the decision. Bound the pool in settings and read only approved instances. Reuse current workspace catalogs. No probe fan-out on dispatch. Missing data excludes the affected candidate. Missing authority or an inconsistent policy snapshot fails the entire request.

Keep I/O in named `Effect.fn` functions on existing services, using typed errors and existing layers. Extract shared target normalization from the current resolver where necessary so inheritance, favorites, option clearing, mode checks and aliases have one owner. Supply an immutable, normalized value to a TypeScript function with the conceptual signature below. These shapes illustrate the proposal.

```text
decide(request, policyVersion, policy, candidates, nowMs)
  -> selected(exact ModelSelection, runtimeMode, interactionMode, explanation)
   | refused(reasons, nextObservationAt?)
```

For a managed request with no model pin, enumerate only the approved catalog pairs within the target constraints. This explicitly replaces single-model inheritance for that opt-in path. Preserve saved options for the relevant model and revalidate the final values, including inherited settings, against billing and mode policy. A role preference orders eligible pairs. A role allowlist can only narrow the project pool.

Each candidate identifies one instance, driver, canonical model and effective option set. It includes project eligibility, adapter capabilities, supported modes, a server-only binding reference, billing verdict and applicable quota evidence. Require a unique canonical result per approved pair. Reject ambiguous aliases, duplicate policy entries and unknown option semantics. Do not read time, environment variables, settings or the network in the pure function.

### 2. Hard gates before preference

Apply gates in order. Record the first failure for each pair in a stable order. A malformed request or attempted escalation fails globally. An incompatible candidate can be excluded without relaxing the request.

| Gate         | Required evidence                                                                                                                                                                                                      | Example reason                                |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| Scope        | Allowed pair, target constraints, caller project and effective workspace agree.                                                                                                                                        | `target_mismatch`                             |
| Availability | Existing provider constraints pass, live V2 adapter, project enabled, installed, ready and positively authenticated.                                                                                                   | `provider_not_ready`                          |
| Capability   | Advertised canonical model, validated effective options, supported runtime and interaction behavior. Apply [mode ceilings](../../apps/server/src/mcp/delegatedTaskModes.ts) and reject incompatible role requirements. | `capability_missing`                          |
| Billing      | Adapter can bind this invocation to a verified subscription, prevent paid paths and keep that invariant through retries.                                                                                               | `billing_unknown` or `paid_route`             |
| Quota        | Complete current evidence for the same binding, plan and model pool, with room in every applicable window.                                                                                                             | `quota_unknown`, `quota_stale` or `quota_low` |

For example, a review policy can limit eligible pairs to those approved for review. A requested reasoning level needs a matching option descriptor. A requested runtime must pass the existing mode checks. If an inherited runtime steps down, show the effective mode and exclude it when a required capability would be lost. Do not infer quality, read-only behavior or tool availability from role names. Add capability requirements only when the adapter can report or enforce them.

### 3. Establish who pays

A successful sign-in, plan label, healthy adapter, visible quota or lack of an API key in T3 settings is insufficient. Introduce a **server-only adapter verdict** for the exact effective launch. Default to `unknown`. Only `included_only` qualifies. Require affirmative evidence of all of the following.

1. The provider's effective account, workspace, credential source and endpoint match the measured subscription. Bind to a stable opaque account reference and configuration revision. Recheck the real child cwd, environment, credential precedence and session reuse. Reject uninspectable overrides, mismatched identities and uncertain account sharing.
2. The exact resolved model, aliases, service tier, tools and options are covered. Block unverified fast tiers, automatic model substitutions and paid add-ons. A provider-reported `executedModel` is useful for auditing after the fact and arrives too late to authorize spend.
3. The provider or isolated runtime **enforces a hard stop at exhaustion**, including in-process retries, nested work and credential renewal. Require a documented, testable restriction on the actual invocation. Reject API-key, metered cloud, custom gateway, proxy pool and automatic credit or overage paths. Never redeem reset credits. Do not change a user's global CLI settings or remove their credentials to make a route qualify.

| Driver      | Start from existing evidence                                                                                                                                                     | Blocker before enabling                                                                                                                            |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Claude Code | [Claude auth classification](../../apps/server/src/provider/ClaudeProvider.ts#L1045) and [workspace model settings](../../apps/server/src/provider/ClaudeCodeModelRoutes.ts#L80) | Verify subscription-only auth in the actual cwd and enforce no extra usage or alternate backend. An observed zero spend cap alone is insufficient. |
| Codex       | [`codexRoutesSpendNativeQuota`](../../apps/server/src/provider/CodexProvider.ts#L136) plus the concrete account and launch config                                                | Verify plan-only behavior at exhaustion, including credits, service tier and session reuse. Review managed subscription sharing separately.        |
| Antigravity | [OAuth method and bucket read](../../apps/server/src/provider/antigravityUsageLimits.ts#L118-L236) plus ACP model mapping                                                        | Verify the effective profile, exact Gemini or third-party pool and hard stop. Reject unsupported methods and nonnumeric responses.                 |

These are release criteria. Source inspection did not establish that any of the three currently meets them. A driver without a safe, non-inference way to obtain and enforce the evidence stays unavailable. Never discover billing behavior by spending trial requests.

### 4. Evaluate quota conservatively

Use [`usageReports` and `usageProbeTime`](../../packages/provider-core/src/server/usageLimits.ts#L55-L97) at the server before serializing or copying snapshots. Reuse [shared scope logic](../../packages/shared/src/usageLimits.ts#L32-L154) for plan windows, model IDs, provider IDs, scoped Claude weekly limits and Antigravity families. Factor common predicates out if needed. Do not change UI semantics to implement a stricter route check.

- Require a successful complete observation for this binding. Proposed initial maximum age is **120 seconds**, inclusive. Reject future timestamps, denied or missing access, unsupported or failed probes, missing required windows, ambiguous scope, invalid numbers and conflicting observations. A retained good snapshot can hide a failed refresh. Require last-attempt outcome and binding freshness from the driver when the published view loses those facts.
- Fold newer matching partial updates conservatively. They may reduce headroom or block the route, never extend freshness or reopen it. A passed reset needs a new complete observation. Accept an absent reset only for a provider-confirmed unstarted or clockless window. Report reset times as hints, never promises.
- Use included allowances only. Never count monthly extra spend, purchased credits or a pooled average as capacity. A positive overage flag disqualifies the route. An absent flag supplies no evidence of a hard stop. Check all binding caps even when display code hides one. Unknown model-specific coverage blocks the pair.
- Compute remaining basis points per applicable window as `10000 - ceil(100 * usedPercent)` using the normalized decimal value. Use the minimum. Proposed reserve is **1,000 basis points**. Reject at or below the reserve. Keep values unrounded for comparison until this conversion. These defaults need review. They do not represent provider thresholds.

### 5. Rank and explain

For each eligible pair, sort by **highest minimum remaining basis points**, then **lowest project preference rank for this role**, then **parent instance first**, then **instance ID and canonical model slug ascending** by JavaScript code-unit order. Missing role preferences tie. Forbid duplicate canonical pairs. No random choice, locale collation, request timing, registry order or model calls. Bind aliases of the same account to the same quota evidence. Multiple instances must never add their percentages.

This distributes work as headroom changes. Percentages measure relative depletion. They cannot compare absolute tokens across plans. Simultaneous requests can choose the same winner before observations change. Reuse [DelegateLaunches](../../apps/server/src/orchestration-v2/DelegateLaunches.ts) for pressure, account queues and fairness. Avoid a second reservation system in v1. The binding's hard stop protects against concurrent external consumption. No quota estimate can guarantee that a task finishes.

**Worked example.** A synthetic `review` request permits all three pairs. Assume each adapter has already proven included-only execution. The figures are remaining percentages from applicable windows.

| Instance   | Remaining | Role rank | Outcome                                 |
| ---------- | --------- | --------- | --------------------------------------- |
| `claude-a` | 74%, 18%  | 1         | Eligible, minimum 1,800 bp              |
| `codex-b`  | 42%, 65%  | 2         | Selected, minimum 4,200 bp              |
| `agy-c`    | 91%, 83%  | 3         | Excluded, full probe is 121 seconds old |

A pin to `agy-c` returns `quota_stale`. With a fresh 42% minimum for `claude-a`, it wins on role rank. With every billing verdict unknown, return `provider_unavailable` and start nothing. Identical inputs produce the same ordered reasons in every case.

Report the winning pair, effective modes, policy version, limiting window, observed age, remaining basis points and winning tie-break to the authorized caller. Bound excluded-pair reasons to approved, caller-visible instances. Add a bounded optional explanation to the delegation result shared by `delegate_task` and `task_status`. Older records can omit it. Use the existing [MCP failure codes](../../packages/contracts/src/orchestratorMcp.ts#L1359-L1382) with concise stable reason text for refusal. Never log prompts, account identifiers, emails, endpoint URLs, tokens or credential fingerprints. Do not add a raw account inventory to `orchestrator_capabilities`.

## Dispatch, retries and the last safe check

1. **Replay before selection.** Preserve capability, thread ownership, caller limits and active/background run checks. Derive the same scoped command ID. For an existing local receipt, reuse V2's validated replay path through a narrow thread-management read, including command type, owner and rejection checks. Recover the committed task and decision without current provider lookup. Never manufacture a new task when events are missing. Keep existing idempotent worktree preparation and wait/wake handling. Reading a result grants no permission to start a turn.
2. **Admit new work.** Require `clientRequestId` for managed requests so a lost response is recoverable. Preserve optional keys on legacy calls. Never include role, policy, clock, quota or winner in the key. After a session change, reconcile by existing task ID under normal read permissions. Do not automatically resubmit an ambiguous call in a new namespace. Document first committed request wins for key reuse. A refusal before command acceptance creates no task or receipt. Recheck for a racing receipt before returning a preflight refusal. A retry with the same key may reconsider a preflight miss. A durable rejection remains a rejection.
3. **Commit once.** Revalidate the exact selection using existing resolution and project guards. Reject any changed model, effective option or binding. Use `delegated_task.request` and [EventSink's existing transaction](../../apps/server/src/orchestration-v2/EventSink.ts#L1409-L1537). Persist a small versioned decision record with the app-owned task and carry a durable managed marker to the child execution path. Use stored events on a race, never the losing candidate. No routing database or second command ID.
4. **Recheck at execution.** Resolve the actual cwd after preparation, admission waits and possible account changes. Enforce the managed marker before any provider operation that could spend, including session creation, resume, retries and recovery. [Turn start](../../apps/server/src/orchestration-v2/ProviderTurnStartService.ts#L4411-L4555) and the adapter both participate. A launch slot is optional, so a check only inside `DelegateLaunches.acquire` is insufficient. Revalidate current project permission, pinned binding, capability, quota and provider-enforced restriction. If the driver cannot keep that binding fixed through send, refuse.
5. **Handle drift without rerouting.** Fail the existing run with a redacted reason and preserve normal terminal delivery. Never auto-switch on quota failure or ambiguous acceptance. Prevent generic recovery from starting an unguarded continuation. A new provider requires a new authorized delegation and key. Do not copy prior context to it automatically.

The decision record should contain only the version, role, selected pair, effective modes, quota summary and bounded reason codes. Keep the private binding revision in server-only persisted state linked to the run, outside client projections. During design review verify how to carry this through outbox recovery, worktree preparation, follow-ups, compaction and child wake runs. Reject execution if a managed marker lacks readable enforcement state. Existing unmarked work retains its old semantics. Disabling selection stops new managed admissions and must never strip restrictions from queued or recovered work. Block downgrade to an unaware worker while managed work remains runnable.

## Alternatives

| Approach                                                               | Advantage                                | Reason to decline or defer                                                                                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ask the parent model to pick from capabilities                         | Almost no server changes                 | The view can be truncated. Instructions cannot bind credentials, guarantee replay or prevent overflow.                                                |
| Extend new-thread fallback or choose the first healthy peer            | Small change with familiar defaults      | Assumes missing exhaustion evidence means eligibility. Registry order and a single fallback omit role and multiple subscriptions.                     |
| Select inside the launch queue                                         | Sees recent pressure and the real cwd    | The child and requested model already exist. Changing them breaks the explanation and can require a context handoff. Keep a final veto there instead. |
| Global scheduler with token forecasts, reservations and live migration | Could smooth bursts and model plan sizes | No reliable cross-plan cost unit. Adds durable state, recovery, context disclosure and duplicate-work risk. Revisit only with measured need.          |

## Implementation sequence after approval

Each row is a separate reviewable change. Stop before execution if any safety prerequisite fails.

| Order | Change                                                                                                                                                            | Exit criterion                                                                                                           |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 1     | Characterize current delegation, replay and usage behavior. Inventory effective launch overrides and hard-stop controls per adapter.                              | Review evidence for at least one enforceable route. Otherwise keep all routes disabled.                                  |
| 2     | Add pure eligibility, ranking and explanation with synthetic inputs. Extract shared scope predicates only where needed.                                           | Permutation tests and denial matrix pass. No production call site.                                                       |
| 3     | Add server-only evidence and binding checks to one adapter at a time, using existing snapshots and fake sessions.                                                 | Prove billing isolation, stale identity refusal and zero billable probes.                                                |
| 4     | Add optional durable decision data, replay lookup and execution guards together, still unreachable by default.                                                    | Crash, race, resume and rollback tests show no unguarded start. Verify compatibility with historical events.             |
| 5     | Wire opt-in project policy and local MCP selection, refusal and explanation. Update settings, wire contracts, agent guidance and all applicable clients together. | Check legacy behavior, remote denial, client parity, MCP evals with free fixtures and latency. Enable only proven paths. |

Rollback first stops new admissions and preserves the execution guard. Drain or explicitly cancel pending managed work before removing guard support. No new daemon, telemetry service or paid evaluation is required.

## Validation plan

Use [server testing conventions](../internals/15_testing.md#server-test-layout), `@effect/vitest`, `TestClock`, `Deferred`, isolated SQLite and [ProviderReplayHarness](../../apps/server/testkit/ProviderReplayHarness.ts). Drain the worker or await persisted events. Never sleep to manufacture a race. Use fake credentials, recorded protocol fixtures and a transport spy that fails on any unintended external request.

| Existing test seam                                                                                                                                                                                                                                                                                                                                                                                           | Extend with                                                                                                                                                                        | Required observation                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Shared usage](../../packages/shared/src/usageLimits.test.ts) and [core merging](../../packages/provider-core/src/server/usageLimits.test.ts)                                                                                                                                                                                                                                                                | Table tests for partial updates, hidden failures, elapsed reset, aliases, distinct pools, duplicate logins, denied access, 120 s boundary and exactly 10% remaining.               | Only complete applicable evidence qualifies. Existing display behavior is unchanged.                                                                               |
| Pure selector and [MCP service](../../apps/server/src/mcp/OrchestratorMcpService.test.ts)                                                                                                                                                                                                                                                                                                                    | Shuffle candidates and windows, equal scores, all roles, slash commands, conflicting pins, driver-only, explicit clearing, inherited tiers, project disablement and mode ceilings. | Same selection and reasons for every permutation. A denied request creates zero children.                                                                          |
| [Registry](../../apps/server/src/provider/ProviderInstanceRegistry.test.ts), [Claude](../../apps/server/src/provider/claudeUsageLimits.test.ts), [Codex](../../apps/server/src/provider/CodexProvider.test.ts) and [Antigravity](../../apps/server/src/provider/antigravityUsageLimits.test.ts)                                                                                                              | API key override, proxy, extra spend, missing hard stop, account rotation, mismatched cwd and provider model substitution.                                                         | Zero disallowed session starts, inference calls and credit redemptions. No sensitive diagnostics.                                                                  |
| [Receipt race](../../apps/server/src/orchestration-v2/Orchestrator.receipt-race.test.ts) and [EventSink](../../apps/server/src/orchestration-v2/EventSink.test.ts)                                                                                                                                                                                                                                           | Two concurrent decisions with different winners, lost response, restart, removed provider, rejected receipt, cross-thread reuse and interrupted worktree preparation.              | One committed task and start intent. Replay returns stored selection and explanation. No duplicate preparation effects.                                            |
| [Worker](../../apps/server/src/orchestration-v2/EffectWorker.test.ts), [turn workspace](../../apps/server/src/orchestration-v2/ProviderTurnStartWorkspace.test.ts) and [recovery](../../apps/server/src/orchestration-v2/UsageLimitRecoveryWorker.test.ts)                                                                                                                                                   | Change auth or quota while queued, exhaust during turn, disable policy, restart without proof, retry on a path without a launch slot.                                              | No alternate starts. Normal terminal notification and cancellation. Guard survives replay and rollback.                                                            |
| [MCP integration](../../apps/server/src/mcp/OrchestratorMcpToolkit.integration.test.ts), [remote](../../apps/server/src/peer/RemoteDelegation.test.ts), [native](../../apps/server/src/mcp/TaskCancelNativeSubagent.integration.test.ts), [switch](../../apps/server/src/orchestration-v2/ProviderSwitchService.test.ts) and [handoff](../../apps/server/src/orchestration-v2/ContextHandoffService.test.ts) | Async and wait, approval, timeout, cancel, direct V2 command, remote and native attempts, explicit switch and follow-up.                                                           | Direct pins cannot bypass policy. No peer launch or switch from managed routing. Unmanaged handoff, task status, native read-only and wake behavior remain intact. |

For each future layer run `vp test run <affected test files>` and `vp run check:changed --concurrency 1`. Measure cold and warm delegation latency and probe counts against baseline. Assert zero new provider calls on ordinary thread creation and legacy send. Test web, desktop, both mobile clients and linked connections when settings or results become visible. Do not run real-model evals under a no-spend mandate.

## Open questions for reviewers

1. Which specific driver, CLI version and account configuration can enforce included-only execution through exhaustion and retries? This blocks activation for that combination.
2. Is project consent sufficient to send a brief and repository context across the approved accounts? Should any projects forbid crossing providers even when a role requests it?
3. Can a stable opaque account revision survive restarts without exposing identity? Where should the private binding live so legacy workers cannot accidentally consume guarded work?
4. Should the initial policy require keys on every managed call, including clients that currently omit them? Are 120 seconds and a 10% reserve practical given probe cadence and consent?
5. Is local MCP coverage sufficient for the first release? Enforcing the same rule for native parents, linked peers or arbitrary shell launches requires separate authority at each execution boundary.
