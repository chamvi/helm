# chamvi monorepo correspondence

Source: `chamvi/chamvi` tag `v0.15.0` (`9cd3889`, 2026-12-28), packages published on npm at 0.15.0. Verify
against the source, never against the 011 plans, whose quoted contract predates the channels rewrite.

| chamvi | Path in the monorepo | Chart counterpart |
|---|---|---|
| `PORT` default 3000, `BASE_PATH` rule `BASE_PATH_PATTERN` `^(?:\/[a-z0-9._~-]+)+$` | `packages/app/src/config/{module,constants}.ts` | container port 3000 `http`, owned env, the `basePath` guard in `templates/validations.yaml` |
| `approvalUrlOf()`: `<PUBLIC_URL><basePath>/ui/approvals?run=&approval=` | `packages/app/src/config/helpers.ts` | `agent-app.publicUrl` derives the origin only (no basePath) |
| `SCHEDULER=false` in start mode: a `cron` channel that validates but never fires | `packages/app/src/modules/scheduler/module.ts` | set on every pod whenever `cronJobs` is non-empty |
| `chamvi run-job <agent> [subscriptionId]` | `packages/cli/src/commands/run-job.ts` | CronJob args `command + [run-job, agent, subscription?]` |
| A job never reloads a folder agent: another stored revision while the agent has unsettled runs is exit 1 (`invalid_run_state`) | `packages/app/src/modules/agents/` (watcher role `job`) | documented under CronJob mode in the chart README |
| cron subscription id `cron:<expression>`, idempotency key `<subscriptionId>@<scheduledAt ISO>` | `packages/channel-cron/src/subscription/module.ts`, `packages/channel-cron/src/tick/module.ts` | `backoffLimit: 0`, `restartPolicy: Never`, `Forbid` |
| `FORCE_EXIT_MS` 90 000 (dev 15 000) | `packages/cli/src/commands/constants.ts` | the shutdown guard's default |
| drain 30 s, close 5 s, readiness delay 0 | `packages/app/src/config/constants.ts` | grace 120 s, preStop 5 s |
| `/healthz`, `/readyz`, `/metrics` under `basePath`, unauthenticated | `packages/http/src/health/module.ts`, `packages/http/src/plugins/` | probes, the test hook, the ServiceMonitor path |
| GitHub deliveries at `<basePath>/channels/github`, webhooks at `<basePath>/channels/webhook/<agent><path>` | `packages/http/src/channels/`, `packages/github/src/webhook/` | README only (one Service port serves all) |
| `SANDBOX_LABELS` `app.kubernetes.io/managed-by: chamvi`, `app.kubernetes.io/component: sandbox` | `packages/sandbox/src/provider/constants.ts` | policy selectors; app pods are `component: app` |
| pods create/get/list/delete, pods/exec get/create (websocket exec) | `packages/sandbox-k8s/src/client/helpers.ts` | the sandbox Role |
| persistentvolumeclaims create/get/list/delete (one claim `chamvi-ws-<id>` per workspace with `persistence`) | `packages/sandbox-k8s/src/client/helpers.ts` | the sandbox Role, only with `sandbox.persistence.enabled` |
| `SANDBOX_PERSISTENCE` (`true`), `SANDBOX_STORAGE_CLASS`, `SANDBOX_SUSPEND_AFTER_MS` (default 30 min, `0` off) | `packages/sandbox/src/module/module.ts` | the chart sets the first two from `sandbox.persistence`; the suspension delay stays an app `env` |
| `SANDBOX_PROVIDER` (`local`/`docker`/`kubernetes`), `SANDBOX_NAMESPACE` required for kubernetes, `SANDBOX_IMAGE` (default `ghcr.io/chamvi/sandbox-dev:trixie`), `SANDBOX_IMAGES`, `DEPLOYMENT` (label `chamvi.dev/deployment`, default `default`), `SANDBOX_GIT_TOKENS` (0.4 refuses a set `CHAMVI_GIT_CREDENTIAL_MODE`) | `packages/sandbox/src/module/module.ts` | the chart sets the namespace only; the provider is the app's choice (`env`) |
| `AGENTS_DIR` (default `./agents` when a directory), entry-less app `createApp({})` | `packages/app/src/modules/agents/`, `packages/cli/src/entry/` | none: agents ship in the image (`/app`) |
| `AGENTS` (optional, comma-separated npm package specifiers of package agents, since 0.5.1, chamvi#121) | `packages/app/src/modules/agents/` | README "The app and its image" only: plain `env` value, the packages ship in the image's `node_modules` |
| provider keys `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GOOGLE_GENERATIVE_AI_API_KEY`, `MISTRAL_API_KEY`, `XAI_API_KEY` for `'<provider>/<model>'` strings | `packages/app/src/models/constants.ts` | README Secrets table |
| `GITHUB_APP_*`, `GITHUB_WEBHOOK_SECRET`, `GITHUB_INSTALLATION_ID`, `GITHUB_API_URL` | `packages/github/src/module/` | README Secrets table |
| `OPENCLAW_*` | `packages/channel-openclaw/src/module/` | README Secrets table |
| `KNOWLEDGE_MODEL` (optional, the managed collections' embedding model, read only by `knowledgeModule()`), routes `<basePath>/knowledge/collections/...` (`knowledge:read`/`knowledge:write`), since 0.5.1 (chamvi#119) | `packages/knowledge/src/module/`, `packages/knowledge/src/routes/` | README "Knowledge collections" only: plain `env` value, key through `secrets`; no template, values or schema change |
| `ENCRYPTION_KEYS` (optional, `<id>:<base64 32-byte key>[,...]`, the first active, read when a module resolves the keyring, e.g. `whatsappModule()`, and since 0.9.0 once the dashboard saves a connection), since 0.8.0 (chamvi#165, #166, #167) | `packages/app/src/keyring/` | README Secret table; passes through `secrets` (`agent-app.envFrom`), no template or values change |
| `CONNECTIONS_ALLOW_PRIVATE` (default `false`), `CONNECTIONS_POLL_MS` (default `5000`), both optional and not secret, since 0.15.0 (chamvi#397, #398) | `packages/app/src/config/schema.ts`, `packages/app/src/modules/` | README upgrade notes; pass through `env`, no template or values change |
| `TELEGRAM_TOKEN`, `TELEGRAM_USERS`, `TELEGRAM_CHATS`, `TELEGRAM_REQUIRE_MENTION` (named: `TELEGRAM_<NAME>_*`), since 0.15.0 (chamvi#405) | `packages/chat-telegram/src/module/` | README Secret table; the token passes through `secrets`, the rest through `env` |
| `TOKENS` `permissions`: `"*"` or a list of permission bindings since 0.9.0; the old string list (`["*"]` included) fails the start | `packages/http/src/auth/static-tokens/` | README Secret table and upgrade notes; `ci/manifests/secret.yaml` uses `"*"` |
| image `ghcr.io/chamvi/node:26`: tini entrypoint, uid 1000, workdir `/app` | `images/node/Dockerfile` | `args` not `command`, the security contexts, `ci/app/Dockerfile` |

Fixed: 0.2.0 double-converted string models in `installDefaultProvider`; chamvi PR #41 fixed it and 0.2.1 (published)
ships the fix. The fixture app passes a model object, so it never depended on that fix.

## First-class skills compatibility check (2026-10-30, unreleased)

Checked monorepo `de1f72e8` (`packages/core/src/skill/`, Engine preparation,
`packages/skills/src/{catalog,runtime,source,bundle,prepare}/`, `packages/app/src/modules/{engine,agents}/`).
`gitSkills` and all filesystem bundle helpers belong to the `@chamvi/skills` main entry; there is no skills `/module`
or app compatibility export. Core owns generic preparation/cancellation and contributed-tool execution; skills owns
domain types, validation, catalogs, source caches/fingerprints and scoped `load_skill`. App forwards defaults and agent extras.
Core/app have no skills dependency; the main entry remains app-free. Factory inputs carry their runtime without
registration, while custom raw values/loaders use skills' `defineSkill`/`defineSkillSource` adapters. Custom loaders
own retrieval and reviewed-pin verification. Globals/code sources prepare before `engineCreated`, folder extras later
before serving. Check skips skill providers and migrate skips preparation. Pin mismatch prevents channels/HTTP/model work.

`charts/agent-app/templates/_helpers.tpl` already supplies uid/gid 1000, a read-only root and writable `/tmp` to both
Deployment and CronJobs. README source/generated docs explain distinct managed `/tmp` corpora, runtime skills
package/Node >=26.0.0/Git (the current base image lacks Git), private source credentials/app egress, startup probes
and clone-settlement shutdown. Existing `probes.startup` timing fields suffice. No new chart values, env variables,
routes, mounts or RBAC. Sandbox policy selects only sandbox pods; source fetches originate in app/job pods.
Ready `loadSkillBundle` snapshots remain compatible with explicit readable image assets. Review content and full
commit pins independently; upgrades preserve saved results but pending/future loads use the new snapshot.
This checks proposed integration, not a newly published package/chart contract.

Runtime ownership rechecked against monorepo `de1f72e8` (2026-10-30). No chart template, values, schema, RBAC,
probe, dependency or fixture changes are needed; this follow-up updates import/ownership guidance only.

## Structured instructions follow-up (2026-10-30, unreleased)

Monorepo `packages/core/src/message/types.ts` exports native SDK message/content aliases, while
`agent/types.ts` defines string-or-readonly-array `AgentInstructions`. App's existing core barrel re-exports them.
`engine/execute/module.ts` sends only the leading system run as SDK instructions; remaining configured messages
retain order in a transient prefix and never enter checkpoints or pending-call replay. Skills runtime metadata is a
separate system block; standalone catalog instructions remain text. `charts/agent-app/README.md.gotmpl` links this
API guidance. Existing string configuration, manifests, values, probes, images, env, routes and RBAC remain compatible.
