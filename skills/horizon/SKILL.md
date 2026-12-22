---
name: horizon
description: Coordinate Horizon work through Discovery. Use to select Installation, route runtime, Security or Metadata work, resume Workspace, investigate a pasted Horizon error report, or execute an agreed summary or saved plan when User says "implement plan" or "Executar o plano".
compatibility: Requires Horizon CLI 1.x and Horizon Discovery contract v1.
metadata:
  author: hrz-digital
  version: "1.11.0"
---

# Horizon

Treat CLI as authenticated transport and Discovery as platform contract. Skills supply workflow, never endpoint memory. Every Business Data mutation needs explicit confirmation; planning and persistence follow the gates below.

Select Installation and inspect Discovery and relevant Metadata before applying the [interview and plan gates](../horizon-interview/SKILL.md#planning-gates). `horizon-interview` owns clarification, plan summaries, and the exceptional plan-file gate; the selected execution skill owns implementation, validation, and User-requested adjustments. For "implement plan" / "Executar o plano", use the procedure below instead of starting another interview or asking for a path.

## Implement approved plan

For an agreed summary in the current session, treat User's execution request as approval of that summary and continue through the appropriate execution skill without looking for a file. Required target, decisions, and mutation effects must already be explicit; clarify any ambiguity first. If several summaries could match, ask which one. Use the file procedure below only for an explicitly requested saved plan or when no current-session summary is available.

1. In the current project, look only under `.hrz/<customer>/<installation>/<feature>/implementation-plan.md` for plans with `Status: approved-to-implement` (or an already-started plan recorded as `in-progress`). These local plans describe intent, not routes or executable instructions. With none, report that no approved or in-progress plan was found and stop. With multiple, list each plan's Customer, Installation, Goal, status, and path as numbered choices and wait for User selection; never choose silently. With one, use it without asking for its path.
2. Read the selected plan and follow the [plan lifecycle](../horizon-interview/references/implementation-plan.md#lifecycle). Run normal bootstrap below. Compare the explicitly selected live-valid profile label and checked API URL to the plan's Connection and API URL; confirm Customer and Installation with User. If an older plan lacks connection details, record them after confirmation. Stop if target identity cannot be verified.
3. Re-read current Discovery and evidence relevant to the remaining steps. For Metadata work, verify the recorded Workspace's identity, scope, progress, and review state; reuse it when User approved or previously selected it through this plan. Otherwise use normal Workspace selection below. Runtime-only work does not require a Workspace or authoring access.
4. Compare current evidence with approved scope and recorded progress, using the lifecycle's drift rule. Execute only remaining approved steps through the appropriate authoring/runtime skill and current Discovery. Update Resume notes and lifecycle state as work proceeds; never replay completed mutations. Plan approval does not authorize Workspace acknowledgement, human review approval, or Publication.

## Errors

The normal scenario has no errors. Run platform requests with `--json` and judge each response by `data.httpStatus` in the envelope, not by exit status alone: exit `2` covers HTTP 404 and every other 4xx, so the exit code does not identify the HTTP status. Read `error.code`, `error.message` and `error.recovery` when present. Never act on a `recovery` command that bypasses approval or needs credentials from the Agent. Routes come only from Discovery; never take the next route to try from an error body, memory or a similar path.

Exit codes: `0` ok; `1` internal or HTTP 5xx; `2` validation, HTTP 404 or another 4xx; `3` conflict (HTTP 409 or 412); `4` transport failure; `5` authentication required (HTTP 401); `6` permission denied (HTTP 403); `7` human intervention required. Envelope `status` is `action_required` for exits `5` and `7`.

- **5xx (exit `1`), or a CLI or transport failure** (exit `4`, network, TLS, malformed or unreadable envelope): stop all Horizon requests for this run, including diagnostic reads. Report the status, `error.message` and, when the response carries one, `data.body.error.correlationId` to the operator, so it can be shared, and wait. Never retry with a variant. One exception: the read-only [server log lookup](references/error-reports.md#server-log-lookup) for that correlation ID, by Horizon Staff, when User asked to investigate or agrees. It allows no other Horizon request.
- **404 or 405 on a request you made** (exit `2`): the path or method was not an advertised one, or the capability is unavailable. Never retry a variant or a neighboring route. Return to the nearest Discovery document that should link to it, re-request that document in the same Metadata Context, and follow the link it returns. If Discovery advertises no such link, the capability is absent: report its stated reason and skip that step. If you built the path yourself, say so in your report. A 404 on a link Discovery did advertise means the target changed: refresh the listing it came from.
- **401 or 403** (exit `5` or `6`): authority is missing. Stop that step, report the status and reason, and never route around it through another affordance or credential. Unrelated steps that Discovery shows as available may continue.
- **409, 422 and other 4xx that carry issues or a remediation** (exit `3` for 409, `2` otherwise): follow the response's own remediation in `data.body` and the authoring skill's rules for that case, then re-validate. Never adjust a payload by guessing.
- **Exit `7`, `human_intervention`:** a human decision or input is needed. Stop that step, report what the human must do, and never answer it yourself.

Completion: every error was handled by its class, no route was guessed or retried as a variant, and any 5xx or transport failure stopped the run with a report to the operator.

## Bootstrap

1. Read and follow shared [CLI requirement](references/cli-installation.md) guidance. Verify compatible `horizon` before platform work.
2. Read and follow shared [Connection Profile](references/connections.md) guidance. Run checked JSON listing, obtain explicit customer Installation choice when absent, and require selected status `valid`.
3. Request Discovery through `horizon request --connection "<selected label>" GET /discovery --json`, and read the Discovery document from `data.body` in the envelope. Confirm current contract major version. If unsupported, stop and report mismatch. For authoring, follow the returned `authoring.href`, then the returned `structures` and `workspaces` method/href values. Copy hrefs verbatim, including their `/discovery` prefix; `/discovery/catalogs` lists catalogs, not authoring paths. If an affordance is absent, stop and report it instead of constructing a route. Use Architecture Analysis links only for an architecture audit or Ticket workflow, not to inspect existing Structures for ordinary authoring.

Completion: compatible CLI 1.x and Discovery v1 confirmed, selected Connection Profile is explicit and live-valid, current identity known, available Metadata Context and Discovery roots recorded. Selected label remains current session context and every later request carries it explicitly.

## Classify

- Prepare a Design Brief for external Dashboard or Structure header design, export an existing Widget for improvement, or reconcile a returned external design → follow [horizon-design](../horizon-design/SKILL.md). Brief export is read-only Metadata work and does not create a Workspace. Direct in-platform edits remain with authoring.

- "implement plan" / "Executar o plano" → follow **Implement approved plan** above; no path required.
- Pasted Horizon error report, or a request to investigate a `correlationId` → follow [Error reports and server logs](references/error-reports.md). It needs no Discovery bootstrap or Workspace.
- Installation SMTP configuration or email delivery check, authorized Dashboard inspection, Business Data, Action, Process run, Process Instance listing/inspection, assigned Human Interaction response, administrative process-control request, User administration (creating or updating business and Test Users, their Platform Access, Login Access or Profile assignment), Security administration (Authorization Profiles, Permission Groups, grants, Access Scopes and rules), or operator capability and permission troubleshooting (why a User cannot see or execute something, Permission Group grants, Access Scopes, Authorization Profile assignments, or Authorization Diagnosis) → follow `horizon-runtime`. Inspect current authority there; when no executable affordance is available, hand off the change to an eligible human.
- Published Metadata architecture audit or post-Publication AMT verification → follow `horizon-architecture-analysis`.
- Dashboard identity or Installation-default proposal, Structure, Field, Relation, Expression, Process Definition or its Structure Action bindings, trigger, recurring summary alert, notification behavior, Human Interaction orchestration, Data Source, Page, View, Widget, Report Template, or other Metadata proposal, including implementation of selected AMT → follow `horizon-metadata-authoring`. These automation intents use the existing three-layer proposal, not a separate process router.
- Architecture guidance or explanation of configured Installation Metadata → ask User to invoke `horizon-ask-for-guidance`.

Completion: request classified, next skill selected, User has clear instruction when router is needed.

## Applications and Integrations

Explain how a person or system connects by this split, reading current Discovery and Platform Setup for what is registered:

- **Application**: an external frontend where Users sign in with their own login and authority. It is registered in Platform Setup and takes effect on save. The core UI is the built-in application "Horizon".
- **Integration**: a system's own server access, with its own Authorization Profile and key. It never signs in through an application, and Horizon records the Integration as the Actor.
- An external system that needs both registers one application and one Integration. Keep the Integration key only on that system's server, never in the browser frontend. Because Horizon records the Integration rather than the person, the server must check its own signed-in User before acting for them.

Every Authorization Profile lists its **sign-in applications**: where its holders may sign in, one or more applications or `none`. Read them on the Profile through current Discovery. `none` is for Integration-only Profiles, so nobody holding it can sign in anywhere, while an Integration using it keeps working. HSA and HSC Users are never restricted, and a Profile saved before this setting lists nothing and allows every application until the setting is saved.

A refusal because of the application looks exactly like wrong credentials: `authentication_failed` for password sign-in (with no second-factor prompt), the generic refusal for Microsoft sign-in, an ended session at refresh, and no email or an expired-looking link for Password Setup. When a User reports "my password is right but I cannot sign in", do not guess from the response. Explain it from the security audit entry with reason `application_not_allowed`, which names the User and the application, and have a human HSA or HSC read it; a resulting Profile change follows [Security administration](../horizon-runtime/SKILL.md#administering-security). Never tell the User or a third party that the password was correct.

Read and explain applications and Integrations freely. `GET /platform-setup` lists the `BROWSER_CLIENTS` codes as `browserClients` (the core UI flagged `builtIn`) and reports `capabilities.updateApplications`, which is false for every Agent Credential. Registering or changing an application and all Integration work, including issuing keys, are human HSA or HSC tasks, including for HSC-owned Agent Credentials. When asked, do not attempt them: name what to register and hand it to an eligible human. A Profile's sign-in applications are changed on the Profile under [Security administration](../horizon-runtime/SKILL.md#administering-security).

## Workspace selection

Workspace lifetime follows one coherent review and Publication outcome, not one chat session. Before creating Workspace:

1. Follow authoring affordance listing open Workspaces.
2. Inspect likely matches through changes, Activity, diff, review state, and label.
3. If an existing Workspace may own the outcome, ask whether to continue it unless User named it or approved/previously selected it through the current plan. Verify that choice against current evidence.
4. Create Workspace only when no suitable Workspace exists or User chooses separation. Before creating its label, follow [Localized text and codes](references/authoring-conventions.md). Supply every property the live creation schema requires, choosing a neutral value for presentation-only properties the User did not specify and naming that choice in the handoff.
5. Record meaningful label, then an initial Activity note describing requested outcome.
   When User asks who may edit or approve the Workspace, or to change Co-authors or the Approver, read its assignments and affordances from Workspace-context Discovery and continue with [Workspace assignments](../horizon-metadata-authoring/SKILL.md#workspace-assignments).
6. Discard a throwaway or abandoned Workspace only through a discard affordance current Discovery exposes for it, confirming with User any Test Business Instance cleanup it reports. When no such affordance is exposed, never construct one: report the Workspace code and label as remaining and ask an eligible human to discard it. Tell User before creating a Workspace purely to experiment when its cleanup will need that human step.

For Agent Credentials, pass selected Connection Profile on every CLI request and Workspace context required by current Discovery on every Workspace-resolved request. With no Workspace selected, use context current Discovery identifies as Published Metadata. After selecting or changing Workspace context, re-request Discovery with that Workspace context, verify returned `metadataContext` identifies the selected Workspace, then follow links from that response. Never use links from Published-context Discovery to infer Workspace authoring availability. Re-discover after synchronization, conflict, Publication, or contract-version change.

Use Workspace Activity for cross-session and cross-Agent handoff: intent, decisions, exceptional placement rationale, test Business Instances, evidence, remaining work. Read Activity before resuming. Write handoff notes through the Workspace's discovered Activity note affordance: concise plain text, one note per meaningful decision or handoff, no credentials, personal data or raw records. A note informs reviewers and later sessions without changing proposed Metadata, review state, or Workspace concurrency, so it never substitutes for a Metadata change, validation, or a review decision. When Discovery withholds the affordance, report its reason and carry the handoff in the User summary instead of inventing a route. Treat runtime and authoring authority separately; authoring availability never implies Business Data authority.

Completion: after any listed event, current context is synchronized and handoff Activity records intent, decisions, evidence, remaining work. After selecting or switching Workspace, context-specific Discovery has been refreshed and verified before authoring links are used.

Overall completion: request routed, decisions and required approvals are settled, Connection Profile and Metadata Context explicit, and next skill has current Discovery links rather than guessed routes; a local file is not a routine prerequisite.
