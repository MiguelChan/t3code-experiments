# How T3 delegates work today

Source review of [MiguelChan/t3code-experiments at c351a33](https://github.com/MiguelChan/t3code-experiments/tree/c351a334918fcec901ed1f81b34dd71f8a9a0bd3). This is the baseline for the [subscription routing RFC](./subscription-routing.md). The diagrams trace the source code. No live account, entitlement or billing behavior was tested.

**Finding.** T3 chooses an instance and model before it creates an app-owned child. It already controls launch pressure on the selected account later. Neither stage establishes that the actual invocation can spend only included subscription quota. Provider-native work and linked environments follow different paths.

## Three ways to delegate

### 1. Local app-owned child

[OrchestratorMcpService](../../apps/server/src/mcp/OrchestratorMcpService.ts#L3739-L3960) owns the MCP call. [ThreadManagementService](../../apps/server/src/orchestration-v2/ThreadManagementService.ts#L963-L1007) guards dispatch. The [V2 orchestrator](../../apps/server/src/orchestration-v2/Orchestrator.ts#L12552-L12809) owns the durable decision to create work.

```mermaid
sequenceDiagram
    participant A as Parent agent
    participant M as OrchestratorMcpService
    participant R as Provider registries
    participant T as Thread management and launch
    participant O as Orchestrator V2 and EventSink
    participant W as Effect worker and turn start
    participant P as Provider adapter
    opt Discovery
        A->>M: orchestrator_capabilities
        M->>R: Snapshots, workspace models, adapter IDs
        M-->>A: Inheritance, constraints, models, modes
    end
    A->>M: delegate_task(task, target?, role?, clientRequestId?)
    M->>M: Check caller, local project and owning run
    M->>T: hasReceipt(stable command ID)
    M->>R: Resolve target, recheck if applicable
    M->>M: Validate modes and derive workspace strategy
    M->>T: dispatch delegated_task.request
    T->>O: Enforce project enablement or replay exemption
    alt Existing receipt
        O->>O: Replay stored events or surface prior rejection
    else New command
        O->>O: Validate parent and adapter, derive IDs
        O->>O: Commit events, projections, effects and receipt
    end
    O-->>T: Return stored events on success
    T-->>M: Events identify child and task
    opt Child run needs workspace preparation
        M->>T: ThreadLaunchService.prepareRun with original IDs
    end
    par Only a pending start effect runs independently
        W->>W: Claim start, acquire delegate admission when applicable
        W->>P: Start selected turn
        P-->>W: Acceptance, progress, result or failure
    and Caller observes task
        M-->>A: Read status now or wait for update
    end
```

The [tool definition](../../apps/server/src/mcp/toolkits/orchestrator/tools.ts#L100-L113) hides delegation from outside clients. [HTTP argument validation](../../apps/server/src/mcp/McpHttpServer.ts#L852-L883) also checks nested target keys, including JSON text. The [handler](../../apps/server/src/mcp/toolkits/orchestrator/handlers.ts#L27-L40) uses the invocation context and calls the service. A thread-scoped caller needs orchestration capability, a matching provider instance and a parent run with a root node. A live background subagent can qualify through the latest run after foreground settlement. V2 checks that the run still qualifies, is not stopping and owns the node. A different local `projectId` fails. Shared checkout is the default. A worktree normally starts at the parent commit, with separate handling for multi-repository projects. The masked dispatch and preparation section protects the committed preparing run if the caller disconnects.

The parent receives a node, an `app_owned` subagent and a turn item. The child gets its own thread, message and run. The `subagent_spawn` transfer records provenance as consumed. The explicit task text is the brief. This path does not automatically replay the parent's conversation into the child.

[Task reads and waits](../../apps/server/src/mcp/OrchestratorMcpService.ts#L2599-L2877) join child progress, follow-ups, pending questions/approvals and result transfers. Requested `model` and optional `executedModel` can differ. Async uses `completionWake: "always"`. Wait starts with `"settled_only"` and upgrades on nonterminal exit, including interruption or timeout. A question or approval can end the wait. The [30-second default and 45-second maximum](../../apps/server/src/mcp/threadAccess.ts#L404-L405) bound observation only. `task_status` reads the owned task and `task_cancel` requests cancellation. A timeout gives no permission to launch a replacement.

### 2. Provider-native child

```mermaid
sequenceDiagram
    participant A as Parent agent
    participant P as Native runtime
    participant C as Native child
    participant V as T3 adapter and V2 projection
    A->>P: Agent or spawn_agent
    P->>C: Provider chooses and starts work
    P-->>V: Native tool or child events when exposed
    V->>V: Project provider_native activity
    C-->>P: Native result
    P-->>A: Provider tool result or native wait
    P-->>V: Completion when reported
```

[Provider instructions](../../packages/provider-core/src/server/orchestrationInstructions.ts#L24-L41) prefer native children for eligible same-provider work when enabled. They direct cross-provider, separately configured, background, overflow and isolated work to `delegate_task` and discourage unrequested fallback. Reviews generally use a new delegation. This guides a model. It cannot enforce billing. [Codex](../../apps/server/src/orchestration-v2/Adapters/CodexAdapter.ts#L1076) varies that guidance for subscription sharing. [Claude](../../apps/server/src/orchestration-v2/Adapters/ClaudeAdapter.ts#L9957) and [Codex](../../apps/server/src/orchestration-v2/Adapters/CodexAdapter.ts#L4698) emit native activity. [Antigravity](../../apps/server/src/orchestration-v2/Adapters/AntigravityAdapter.ts#L175-L208) can report a batch without child session IDs.

No T3 `delegated_task.request` or MCP command receipt gates that native start. Where T3 exposes a native thread, it is [read-only for sends](../../packages/contracts/src/orchestratorMcp.ts#L250-L272). Follow-up and interruption depend on the provider and parent. Counting projected rows as dispatchable jobs would double-count work.

### 3. Linked environment

```mermaid
sequenceDiagram
    participant A as Parent agent
    participant M as Local MCP service
    participant D as RemoteDelegation
    participant R as Linked environment
    participant V as Local V2
    A->>M: delegate_task with remote environmentId
    M->>D: Check scope and take remote branch
    D->>R: Resolve project and provider as needed
    D->>R: t3_thread_launch with scoped request key
    R-->>D: Thread, run and actual selection
    D->>V: delegated_task.remote.request with related key
    V-->>D: Committed task
    D-->>M: Local task ID
    M-->>A: Task state with remoteChild
    D->>R: Observe linked thread or forward cancellation
    D->>V: Record remote result
```

[RemoteDelegation](../../apps/server/src/peer/RemoteDelegation.ts#L300-L455) runs before the local resolver. A different instance there needs a model. Project matching can use repository identity, and the link limits permission. Launching there precedes recording here. The launch key includes the parent thread and request key, while the local command includes the namespace and `remote-delegate`. Retrying can recover both halves. The two commits can fail independently. A local-only policy installed after this branch would miss remote starts.

## Selection and capabilities

| Source                                                                                                                                                                             | Current behavior                                                                                                                                                                                                                                                         | Implication for routing                                                                                          |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| [MCP schemas](../../packages/contracts/src/orchestratorMcp.ts#L129-L236)                                                                                                           | `OrchestratorMcpTarget` accepts instance, driver, model, options, environment and project. Delegation accepts an object or JSON text. Options decode from selections or a record. `create_threads` shares the target.                                                    | Keep delegation policy off the shared target unless every consumer should change.                                |
| [Roles and modes](../../apps/server/src/mcp/delegatedTaskModes.ts)                                                                                                                 | `implementation`, `research`, `review`, `design` and `test` add a role prefix. Absent or `general` and leading slash commands keep the text. Explicit mode escalation is denied. An unsupported inherited runtime can step down. Agent mode picks have a separate guard. | Roles confer no capabilities. Preserve permission checks independently of selection.                             |
| [ProviderInstanceRegistry](../../apps/server/src/provider/ProviderInstanceRegistry.ts#L512-L708)                                                                                   | Reconciles configurations, secrets and scoped live instances keyed by instance ID. Closes superseded scopes, tracks unavailable snapshots separately and publishes changes.                                                                                              | A driver name cannot identify a login. An instance ID can survive a credential change.                           |
| [ProviderRegistry](../../apps/server/src/provider/ProviderRegistry.ts) and [ProviderAdapterRegistryV2](../../apps/server/src/orchestration-v2/ProviderAdapterRegistry.ts#L66-L177) | The first publishes provider snapshots and refreshes instance, workspace and usage data. The second looks up live adapters and metadata including continuation key and capabilities. Its list maps live instances to IDs.                                                | Join snapshots and runnable adapters by instance. Membership alone establishes neither auth nor model support.   |
| [Capabilities](../../apps/server/src/mcp/OrchestratorMcpService.ts#L3543-L3738)                                                                                                    | Can refresh unhealthy instances, invalidate catalogs and scan workspace models. Applies caller project settings and search/list limits. Both child flags currently reflect the same constraints.                                                                         | The model sees a bounded discovery view. Never use its order or omitted rows as the authoritative candidate set. |

[Resolution](../../apps/server/src/mcp/OrchestratorMcpService.ts#L2257-L2505) honors explicit instance, rejects conflicting driver, otherwise prefers the healthy parent for a driver and then the first healthy project-enabled peer in snapshot order. Without either selector it inherits the parent instance. [Constraints](../../apps/server/src/mcp/OrchestratorMcpService.ts#L684-L709) exclude missing adapters, unavailable, disabled, uninstalled, error and unauthenticated providers. Unknown auth alone is not rejected. A known instance can trigger a workspace rescan for invalid options or refresh on unavailable provider/model.

An omitted model inherits on the same instance. Else the default favors a visible favorite, then visible order, then the first catalog entry. The resolver accommodates aliases, Antigravity thinking suffixes and option-driven catalog changes. Matching selections inherit options, others can use project settings. Explicit values override, empty clears, and a tier safeguard applies on a changed selection or clear. This is separate from verifying who pays for the resulting options.

## Quota evidence and launch control

[Usage contracts](../../packages/contracts/src/providerUsageLimits.ts#L13-L79) distinguish windows, access, probe status, reset credits and optional overage. [Provider-core](../../packages/provider-core/src/server/usageLimits.ts#L55-L208) merges partial updates and can retain old windows after a failed probe. `usageReports` distinguishes a full probe from newer ticks. `usageProbeTime` tracks underlying probe time, including retained workspace identity. A recent top-level `checkedAt` cannot prove every window is fresh.

| Provider                    | Evidence the code can supply                                                                                                                                                                                                                                                                                                                                                                                        | What remains unproven                                                                                                                                                                   |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Claude Code (`claudeAgent`) | [Auth classification](../../apps/server/src/provider/ClaudeProvider.ts#L1045-L1098) accounts for cloud routes, custom endpoints and API keys. [Usage](../../apps/server/src/provider/claudeUsageLimits.ts#L179-L236) includes five-hour, weekly, scoped, monthly spend and sometimes zero spend cap. [Driver](../../apps/server/src/provider/Drivers/ClaudeDriver.ts#L700-L706) can resolve a workspace credential. | A subscription label, missing spend window or late overage event cannot guarantee the effective checkout has extra usage disabled.                                                      |
| Codex (`codex`)             | [Native route check](../../apps/server/src/provider/CodexProvider.ts#L109-L141) considers auth requirements, account type and configured endpoint. [Conversion](../../apps/server/src/provider/codexUsageLimits.ts#L60-L99) distinguishes primary, secondary and individual limits and omits other limit IDs from the main allowance.                                                                               | Native routing does not certify that credits or paid overflow are impossible. Managed auth has a [separate snapshot path](../../apps/server/src/provider/CodexProvider.ts#L1406-L1452). |
| Antigravity (`antigravity`) | [Quota reader](../../apps/server/src/provider/antigravityUsageLimits.ts#L84-L236) handles personal/business OAuth, separate Gemini and third-party buckets, and epoch timestamps for unused buckets. API-key and Agent Platform modes are unsupported for this read. Some managed accounts only supply guidance.                                                                                                    | A successful command can lack numeric quota. A model family does not identify its billing provider.                                                                                     |

[Shared usage helpers](../../packages/shared/src/usageLimits.ts#L32-L193) already handle plan windows, scoped Claude limits and Antigravity aliases and pools. `exhaustedUsageWindow` skips allowed overage and elapsed resets. Its empty result also covers missing data. `resolveNewThreadModelSelection` can replace an exhausted implicit default with one configured fallback and preserves explicit selections. The [project toolkit](../../apps/server/src/mcp/toolkits/project/handlers.ts#L578) and [workflow agent launcher](../../apps/server/src/workflows/WorkflowAgentThreads.ts#L240) use this helper. Local `delegateTask` uses its own resolver. [Pooling](../../packages/shared/src/usageLimits.ts#L733) and [account and hub reports](../../packages/shared/src/usageLimits.ts#L1159) help present usage, but the same driver can have several accounts and a hub can choose another route.

[ProviderTurnStartService](../../apps/server/src/orchestration-v2/ProviderTurnStartService.ts#L4411-L4555) calls [DelegateLaunches](../../apps/server/src/orchestration-v2/DelegateLaunches.ts#L443-L525) when a launch slot accompanies a qualifying agent-created start on a delegated thread. It groups work by credential binding where possible, accounts for cwd, queues fairly across parents and checkouts, and reacts to pressure and model/account holds. Its [five-minute quota wait bound](../../apps/server/src/orchestration-v2/DelegateLaunches.ts#L31-L43) differs from MCP wait. An exceeded hold can fail the starting run with a reset time. [RunExecutionService](../../apps/server/src/orchestration-v2/RunExecutionService.ts) reports acceptance, failure signals and finish. [Limit recovery](../../apps/server/src/orchestration-v2/usageLimitRecovery.ts) can arm or resume work under existing rules. None of these selects a competing subscription for the initial child.

## Retry and context boundaries

[Command identity](../../apps/server/src/mcp/OrchestratorMcpService.ts#L1115-L1130) combines the invocation request namespace, operation and request key, with an optional index for other operations. The [MCP session registry](../../apps/server/src/mcp/McpSessionRegistry.ts#L131-L140) sets the namespace to a fresh provider session ID. A new session with the same client key is a distinct command. Missing `clientRequestId` generates a UUID. Local delegation uses `delegate-task`. Its check of [`hasReceipt`](../../apps/server/src/orchestration-v2/ThreadManagementService.ts#L838-L848) tests existence, even though the local variable mentions acceptance. On a hit, some model, agent mode, project and worktree checks are skipped. Target resolution still happens, so a vanished provider or changed health can prevent reaching replay.

[Receipt replay](../../apps/server/src/orchestration-v2/Orchestrator.ts#L20926-L20959) surfaces rejection or checks thread ownership and reads events by command ID. It does not compare a new routing score or task body. The task node, child thread, message and turn item IDs derive from that command. [EventSink](../../apps/server/src/orchestration-v2/EventSink.ts#L1389-L1539) reserves the receipt in the transaction with events, projection updates and outbox effects. A racing loser must use the winner's events. This deduplicates durable commands. An external CLI can still leave an ambiguous result.

Changing an existing thread follows [ProviderSwitchService](../../apps/server/src/orchestration-v2/ProviderSwitchService.ts#L61-L177) and [session transition policy](../../apps/server/src/orchestration-v2/ProviderSessionTransitionPolicy.ts). The adapter classifies same-instance selection changes. Compatible continuation identities can allow restart and resume across instances. Driver or continuation mismatch requires a new session with handoff. Other outcomes include reuse, in-session change and rejection. Session release depends on the transition.

For history that must travel, [V2](../../apps/server/src/orchestration-v2/Orchestrator.ts#L11790-L11850) chooses full history or a delta since the target last saw the thread. [ContextHandoffService](../../apps/server/src/orchestration-v2/ContextHandoffService.ts#L759-L862) selects bounded history and renders it locally, tracking omissions and coverage. [Delivery](../../apps/server/src/orchestration-v2/ContextHandoffDelivery.ts#L57) tracks pending, injected or inline context. A switch can expose earlier messages and tool output to a new provider. This is why the RFC excludes automatic mid-run switching.

## What the tests already establish

The [MCP service suite](../../apps/server/src/mcp/OrchestratorMcpService.test.ts#L3120-L3738) covers project-disabled peers, interrupted worktree preparation, replay after catalog removal and cancelled blocking waits. [Toolkit integration](../../apps/server/src/mcp/OrchestratorMcpToolkit.integration.test.ts#L294-L406) exercises calls against a replay provider. [Delegated task stories](../../apps/server/stories/DelegatedTasks.story.ts#L900-L947) cover a usage-limited child settling its parent once with follow-ups queued. [Worker tests](../../apps/server/src/orchestration-v2/EffectWorker.test.ts#L733-L998) cover holds without usage windows and hub refill. These cases exercise orchestration and recovery. They do not certify billing isolation.
