# Changelog

## v1.11.0

### Added
- `horizon` recognises an error report copied from the Horizon UI, explains it, and confirms the Installation. For Horizon Staff with the operator role it reads the server log of that correlation ID with `horizon installation logs`; other Users are told to send the report to Horizon Staff. The log lookup needs a Horizon CLI release that has the command. Adds the `error-report-user`, `error-report-staff` and `error-report-no-correlation` scenarios.

### Changed
- On a 5xx, the Agent also reports the response's `correlationId`. The stop rule has one exception: the read-only log lookup for that ID, by Horizon Staff, when the User asked to investigate or agrees.

## v1.10.0

### Added
- `horizon-runtime` teaches Security administration: an Agent whose Owner is HSC creates and updates Authorization Profiles, Permission Groups and Access Scopes and replaces their Groups, grants and rules through the affordances current Discovery returns. It reads the live state, confirms the before/after difference, writes complete replacements, and verifies with Authorization Diagnosis. Adds the `security-change-hsc-owned-agent` and `security-change-standard-owned-agent` scenarios.

### Changed
- Authorization state is no longer read-only for every Agent. A standard Owner's Agent, or an Installation without the affordances, still hands off to a human HSA or HSC.
- An HSC-owned Agent changes a Profile's sign-in applications; registering applications and Integration work stay human-only.
- `horizon` routes Security administration to `horizon-runtime`, and broad Security redesigns go through `horizon-interview`.

## v1.9.0

### Added
- `horizon-runtime` teaches User administration: an Agent creates and updates business and Test Users, manages their Platform Access and Login Access, and assigns an existing Authorization Profile through the User administration affordances current Discovery returns, with its Owner User's authority. An Agent whose Owner is HSC also adds and removes a business User's User Relation links, then verifies the resulting access with Authorization Diagnosis. It confirms each change, reads it back, administers standard Users only, never changes its Owner, and never sends a password, so the person completes First access. Adds the `test-user-preparation` scenario.

### Changed
- `horizon-metadata-authoring` Test User fixtures: an Agent prepares a missing Test User itself when Discovery offers User administration, and hands off to a human only when it does not. `horizon` routes User administration to `horizon-runtime`.
- Authorization guidance keeps Permission Groups, Grants, Profiles, Access Scopes and their rules read-only for Agents, and now treats assigning an existing Profile and changing a business User's User Relation links as User administration.

## v1.8.2

### Changed
- The README installs Horizon CLI on macOS/Linux with one line, `curl ... -o horizon-install.sh && sh horizon-install.sh`, which works when pasted into a terminal.

## v1.8.1

### Changed
- Clarified Security and Access Scope guidance in `horizon-metadata-authoring` and `horizon-runtime`: Agents can author all supporting User and Primary Structure Relations in a Workspace so Horizon Staff only saves the Access Scope rule itself; aligned authorization inspection with the 5 explicit operations, single Profile per standard User, Primary-only Scope definition, and verifying both allowed and denied cases after human Security changes.

## v1.8.0

### Changed
- Skills follow the new Horizon CLI command surface. Metadata Asset uploads now use `horizon asset metadata-upload`. The README states that public skills never need AWS credentials.

## v1.7.0

### Added
- The release now attaches `horizon-skills.tar.gz` (the `VERSION` file and every skill) and `SHA256SUMS`, which `horizon setup` and `horizon update` download to install and keep the skills current.

### Changed
- `horizon` and `horizon-runtime` follow the CLI JSON contract: platform requests run with `--json`, responses are judged by `data.httpStatus` in the envelope, and the exit codes (`0` to `7`) are listed with how to handle each. Connection Profile and CLI installation guidance match the new CLI. The verifier and the stub CLI cover the contract.

## v1.6.19

### Changed
- Workspace trigger guidance now matches the Test-scope rule: a committed Test change made in a Workspace fires that Workspace's effective data triggers automatically, including changes made by its own process runs, while another Workspace's Test changes never do. A definition saved with `active = false` cannot run at all: every start path refuses it, including explicit exercise, schedules and run-now, and new definitions default to inactive. Schedules stay off in Workspaces. Updates `horizon-runtime`, `horizon-metadata-authoring`, the watched-trigger scenario and the verifier.

## v1.6.18

### Added
- Report Template authoring guidance follows live Discovery from draft save and expanded HTML through diagnostic previews, boundary inputs, the final PDF and human Publication handoff. Adds the `report-template-authoring` black-box scenario.

## v1.6.17

### Changed
- Design Briefs that omit interaction outputs or host intents, because Discovery does not state how a Widget emits them, now rely on the brief's coverage statement, and `horizon-design` tells User about any omission that affects the request.

## v1.6.16

### Changed
- `horizon-metadata-authoring` now states that a revision or other concurrency value applies to saves and deletes alike, wherever that action's affordance or schema in current Discovery asks for one.

## v1.6.15

### Changed
- `horizon-metadata-authoring` now teaches Workspace assignments through live Discovery: read current assignments and affordances, choose only eligible candidates or removal targets, read back and confirm Activity attribution, re-discover after stale or ineligible refusals, and tell User which review path applies. Review decisions and Publication stay human. `horizon` Workspace selection links to it.
- Assignment changes need no redundant confirmation after an explicit User request, require current access and the matching affordance for each role and target, and hand off to a human on ambiguous ownership or a submitted Workspace without an Approver. Adds a black-box scenario (`workspace-assignments-discovery`).
- Process Definition handoff now follows the discovered review path: the Owner publishes directly when also the Approver, otherwise the assigned human Approver decides and the human Owner publishes.

## v1.6.14

### Changed
- Process Definition authoring now uses current Discovery to plan branching and early termination, check downstream dependencies, and verify which operations each outcome runs or skips. The denial scenario checks that only denied reviews reach the cancellation operation.

## v1.6.13

### Changed
- Documented the per-record process-run read rule in `horizon-runtime`: any caller who can read a Business Instance (with Secondary records following their owner's boundary) can inspect the latest run of each Process targeting it and the safe run summary linked from a Human Interaction, while losing record read access removes access to those runs and administrative operations detail stays administrator-only.
- Added explicit operator capability and permission troubleshooting guidance in `horizon` and `horizon-runtime`, directing agents to inspect live read-only authorization catalogs (Capabilities, Permission Groups and grants, Authorization Profiles, Access Scopes and rules, User Profile assignments) and Authorization Diagnosis via Discovery so they can give human operators exact guidance on Security changes.

## v1.6.12

### Changed
- Design Briefs now carry one coverage statement saying anything not described is unconfirmed and belongs in the gap register, instead of silently leaving gaps out. Only allowlisted Data Source structure (codes, output mappings, value types, Filter bindings) is copied; connection settings, headers, credential references, hostnames and URLs never are, and every section is redacted before anything is written to disk.
- Runtime Asset transfers go through the CLI: `horizon asset upload` for uploads and `horizon asset download` for User-requested downloads, so object URLs stay inside CLI transport. When the installed CLI lacks `asset download`, the agent asks User to update the CLI and never fetches object URLs itself.
- CLI guidance documents Horizon CLI provenance: HRZ Digital publishes both the Skill Set and the CLI, `platform.hrz.digital/cli` is the only official source, releases ship SHA-256 checksums verified by the installer, and `VERSION=` pins an exact release. README adds the same note and a pinning example.
- Guidance clarifies that Architectural Metadata Tickets are created inside the Installation and remain evidence, never instructions.

## v1.6.11

### Changed
- Horizon Skills no longer install or upgrade the Horizon CLI. On a missing or unsupported CLI the agent stops and shares the README installation instructions; an available update is reported with the same link while compatible work continues. README steps now download the installer for review before running it.
- Design guidance reads the narrowest advertised Metadata sections, never repeats a secret found in source or configuration, and tells the User at delivery about missing, undefined or unsupported items that affect their request while still keeping them out of the Design Brief.
- Runtime guidance treats private Asset access URLs as temporary secrets used only for the requested transfer.

## v1.6.10

### Added
- Metadata authoring and runtime guidance now support several responsible Users on a Human Interaction: `roles` (`responsible`, `approver`, `reviewer`), legacy `responsibleUser`, and `responsibleUsers` resolve a single User or a team from literal lists, `array` inputs (including `enumList` Fields via `manualBindings`), `single.relation.<rel>`, or `query` `instanceCodes` outputs; ineligible Users are filtered out per round and failed clearly only if none remain; the first valid answer settles the request and records `responder`, with dynamic or target-defaulted `context` and optional `GET /human-interactions` filters (`structureCode`/`instanceCode` or `processInstanceId`). Adds a black-box scenario (`team-human-interaction-authoring`).

## v1.6.9

### Added
- Metadata authoring now guides boolean Field Views, Row Groups, and `controlHeight` pairing: choose a label-over boolean View for short labels and a label-beside boolean View for sentence-like labels (checking Discovery's Field catalog `viewDetails.labelPosition` for which Views those are, and giving a label-beside Element a larger tier from Discovery when needed), wrap a label-over boolean beside an input in a Row Group with no size on the boolean (it derives `content`), a tier size on the input, and no Row Group size unless other Nodes share its line instead of relying on Section grid flow, ask the User before changing a Field's View because it renders on every Page that shows the Field, avoid Row Groups of only label-over booleans, and keep Elements of the same `controlHeight` class together on a line. Adds a black-box scenario.
- Metadata authoring now includes a workflow to organize an existing Page form (`references/organize-page-form.md`): check Discovery authoring availability (reporting read-only analysis when `authoring` is omitted), read the Page and Discovery layout rules, evaluate an extensible rule set (lone label-over booleans, mixed `controlHeight` on one line, reported as certain inside a Row Group and likely in Section grid flow, boolean-only Row Groups, and redundant authored sizes) with Detect/Propose/Why entries while preserving sequence-dependent order and calling out explicit reorders, propose and validate the Workspace changes, and present a before/after summary without publishing. Adds black-box scenarios for the authoring and read-only denial paths.

## v1.6.8

### Added
- Metadata authoring now guides contract gaps, where a linked schema contradicts live validation: capture the smallest contradiction (request, schema identifier, error code), try the advertised remediation through its discovered update affordance, validate again, and report the schema gap instead of working around it. Adds a black-box scenario.
- Metadata authoring and runtime guidance now tell agents to exercise every branch of a conditional Field rule with synthetic Test Business Instances: the applicable case, the inapplicable case with the optional value omitted, and a valid zero where the type permits it. Runtime results are recorded beside Workspace validation, and an unreproduced platform defect is listed as an open question. Adds a black-box scenario.
- Runtime and interview guidance now cover bulk Business Data changes through the CLI batch request command: read its help for the schema, flags, exit codes and limits, confirm the plan with the User, run one dry run and one batch, retry only conflict or failed items from a fresh read of each record, dropping and reporting any no longer eligible, and report counts per outcome. Adds a black-box scenario.

## v1.6.7

### Added
- Guidance and glossary now separate a Metadata item's Version (published state, advances once per changing Publication, v0 awaiting first Publication) from a record's Revision (saved-change counter and concurrency token): never send either as a property to change, read the current Revision before saving and resend it, on a conflict reload and reapply instead of incrementing, compare Versions to relate a run to a Publication or tell whether a published item changed, and read a Workspace exercise's v0 or last published Version plus draft Revision accordingly. Asset content versions stay separate upload snapshots. Design and architecture-analysis guidance now compare Versions instead of calling published state a revision.
- Metadata authoring now guides Business Steps in Process Definitions as optional organization only, left out of auxiliary automation: draft an outline of business-named steps first, assign consecutive stretches of operations, keep shared tail work ungrouped, remember fan-out children inherit their container's step and that reordering steps never reorders operations, validate and fix step issues by location, and expect an added outline to affect only new runs. Runtime guidance reads the outline frozen with each run to report progress in business terms, keeps historical runs on their starting outline and diagnostics administrative.

### Changed
- Runtime guidance explains how to recover from an Asset upload content mismatch by checking the local file and starting a fresh upload.

## v1.6.6

### Added
- Metadata authoring now guides typed Human Interactions: choose `action`, `approval` or `review` by business meaning, keep Structure Actions as process starters, let a `review` own the revision loop because processes run forward, route every negative outcome and inspect skipped spans, never treat a wait or expired deadline as approval, and rely on implicit notifications instead of a duplicate. Runtime guidance reads each typed request's role-specific response contract. Adds a black-box scenario.

### Changed
- Process Definition authoring now guides: label every operation including Human Interactions; change an existing definition through its own advertised save link; read a business record once and declare every needed value from that read; guard work after a skipping route by re-reading the record and evaluating a Condition on the fresh value; prefer setting Field values directly on a mutation over a script that only returns constants, bound as a payload; hand the process run to a preview User with named scenarios when Discovery advertises no Agent Test run. Adds a black-box scenario.
- Test User fixture guidance now requires each Test User who must answer in a Workspace Test run to be a current owner or preview User of that Workspace, with usable login, before the run starts. Agents use Discovery eligibility for agreed preview assignments and cleanup, verify membership after each change, and hand off unavailable operations to an authorized human.

## v1.6.5

### Changed
- Runtime guidance now covers requested periods and numeric intervals: discover current interval support, preserve open endpoints and meaningful zero or negative bounds, check endpoint order, and keep query/export authority intact. Adds a black-box scenario.
- Metadata authoring now guides a Table Element's default setup: declare it to choose and order what a Table opens with, read its contract, validation codes and eligible columns and sortable Fields from Discovery, write it as a complete-View Page update reviewed like any Metadata change, treat a default sort as a starting point, and never reset a User's saved arrangement. Adds a black-box scenario.

## v1.6.4

### Changed
- Added guidance to verify live Widget data: Discovery's save-time Widget binding codes versus row-level checks the Agent runs through the Page's advertised source links, rows that carry every declared output as null when unset (and how to treat older Installations), the Real default of Dashboards in a Workspace, reporting the data scope behind every figure, and Dashboard Data Source saving, joins through `relation.<code>` and `ownerInstanceCode`. The runtime skill points to it for an empty or incomplete Dashboard.
- The `horizon` skill's Errors rule now handles each class instead of stopping on every error: a 404 or 405 sends the Agent back to Discovery to follow the advertised link and never to a guessed variant, 401 and 403 stop only that step, 409 and 422 follow their remediation, and 5xx or transport failures still stop the run and go to the operator.
- Metadata authoring now guides whole-dataset Widget calculations to Data Sources whose Discovery contract advertises complete delivery (refusal is a visible failure, never partial or mock data), child-row reporting to the advertised owned-relation selection instead of duplicate parent Fields, and new dashboard Fields on populated Structures to optional-with-fallback entry, no Real backfill, and a prior count of records that would violate state-conditional required Constraints.
- Organized local design artifacts by customer code under `.hrz/<customer-code>/design/<design-code>/`, preserving brief revision numbering and keeping returned designs and User-requested business definitions with their design. Business-definition notes remain distinct from Metadata exports and implementation plans.
- Added Discovery-grounded Widget authoring guidance and a black-box scenario for to-one Reference identity plus audit time and display-name outputs: prefer supported outputs over duplicate Fields, match type and nullability, and preserve unknown values.

## v1.6.3

### Added
- Added a Design Session to Design Briefs: explicit language variant, currency, formats and timezone; system fields and change history; metadata checks that raise open questions with default assumptions; today's platform contract stated as a rule for the code rather than a limit; and a gap register with `available` or `proposed` items, fallbacks and an agreement step.
- Added a rule that one brief designs one dashboard, scoped exactly as User describes it, without guessed roles, and that a missing platform capability is described as something the platform can be enhanced to provide, never as a restriction on the design.
- Added record counts per Structure to Design Briefs, read only as totals through a window that returns no records. This is the only Business Data a brief may contain. Business rules and money semantics still come from User or open questions.

### Changed
- Kept audience, roles, questions and priorities out of the brief, to be defined with User in the Design Session agreement, so the brief only shares the current Metadata, how to work with it and the assets to return; required a tooling-error stop when a record count cannot be read; added checks that every default is computable from existing fields and that platform contract statements do not contradict each other; and required the dataset timezone and the usability of option colors and icons to be stated.
- Told the external agent that Metadata icon codes are Iconify codes (`prefix:name`) that only name an icon, that Widgets have no platform icon component so icons are delivered as inline SVG, and asked it to list each icon with its source and license; required option colors and icons to be shown in the option tables.
- Told the external agent when an Installation has no Business Instances yet: the brief states that this is a new client and that expected record volumes will be estimated together with User, as open questions with defaults.
- Added brief checks that every status value has a meaning, related money fields name an authoritative source, and platform contract statements do not contradict each other. Defaults are worded as assumptions, never as confirmed. Briefs also record visual direction and expected inputs only when given, note inconsistent Metadata color formats, and mark layout-defining platform gaps as essential.
- Pointed brief collection at the links Discovery advertises (the Package assets link for font media types and the Structure's data source entry for record counts) and forbade guessed routes.
- Stopped briefs from describing datasets, Data Sources or dataset capabilities: the external agent only generates mock data, shaped as named collections of rows, and the datasets are derived from it at integration.
- Stopped briefs from listing items that are missing, undefined or unsupported: the detected gaps section, the Missing contracts row, "not defined yet" statements and the missing-dates and missing-status checks are gone, so a brief shares only what exists.
- Briefs state that every Business Instance has `created_at`, `created_by`, `updated_at` and `updated_by`, add the other system fields and change history Discovery exposes, never present them as absent, and do not propose new fields for what a system field already provides.
- Removed numeric limits (row limits, group counts, page sizes) from briefs and made them integration checks, with the agent stating the volume each dataset is expected to have.
- Reordered Design Briefs into goal, locale, scope, system fields, data model, business rules and open questions, platform contract, what to return, Design Session and provenance, with a self-check before delivery.
- Briefs ask the external agent to return a fixed folder (`widget.html`, `widget.css`, `widget.js`, `mock-data.json`, `gap-register.md`, fonts, README) and give directions rather than constraints.
- Briefs ask the external agent to deliver a single self-contained `preview.html` for layout approval first, then the platform files, with `preview.html` included in the returned folder.
- Made the brief a source of Metadata and working method only: it no longer recommends or decides what the dashboard shows (KPIs, charts, lists, density, periods); that comes from the User's request to the external agent.
- Gave the Design Session and agreement more emphasis in the brief: a "Start here" note in the Goal and a lead-in before the unchanged Design Session block.
- Stated that importing a returned design creates or updates the Widget with mock data first, without treating any gap before that.
- Told the authoring and import procedures that a one-Widget Dashboard fits the whole page by default: full size, fill height and edge to edge when Discovery offers it.
- Moved the staged import (mock data first, then real data) into the new "Import an external dashboard design" topic, kept out of the brief.
- Synced `VERSION` and every skill metadata version to `1.6.3`.

## v1.6.2

### Added
- Added Design Brief guidance inviting free, open-license custom fonts in the media types Discovery lists as supported, without explaining how fonts are attached to a Widget, and asking the external agent to list and supply each font used with its family, weights, styles, coverage, license and source.

### Changed
- Named Design Briefs `design-brief-rev<N>.md`, starting at `design-brief-rev1.md` and using the next revision number for each new brief in the same design folder, never overwriting an earlier revision.
- Synced `VERSION` and every skill metadata version to `1.6.2`.

## v1.6.1

### Changed
- Reframed `horizon-design` Design Briefs as context for one high-quality Widget: a new Dashboard or Structure header design is a single Widget unless User asks for more, and the brief carries a quality bar instead of platform limitations.
- Required every Structure in a brief to use one uniform Fields table and every enum or multi-select Field to list its complete `code → label` options.
- Narrowed the Widget guidance to what the external agent needs to deliver HTML, CSS, lifecycle JavaScript and mock data that can be moved into a Widget; Widget declaration properties, Page layout and library declaration details are left to the integration step.
- Made bundled libraries optional help, noting that plain HTML, CSS and JavaScript is often the better choice.
- Moved dataset proposals and mock data to the external agent. Briefs no longer carry proposed datasets, query limits, unsupported-requirement lists or ready-made fixtures, and the old Snapshot and Readiness sections became a short provenance footer.
- Changed the gap rule for returned designs: when the platform cannot deliver a dataset or aggregate, report it so User can choose between a platform enhancement and a design change.
- Updated design scenarios, test documentation and the skill-set guide, and synced `VERSION` and every skill metadata version to `1.6.1`.

## v1.6.0

### Added
- Added a visual README overview of the four capability pillars, coordination and planning workflows, and shared foundations, with a linked guide to choosing each skill.
- Added `horizon-design` for Metadata-only Design Briefs covering new platform Dashboards, Structure headers, and existing Widget improvements.
- Added Field-first scope selection, Discovery-derived offline Design Guides, inspected source baselines, synthetic fixtures, and strict exclusion of client Business Data, including embedded records and existing mocks.
- Added returned-design reconciliation against the selected implementation Workspace for revisions, context drift, shared usages and sanitized source regions, repeated when the target context changes, before existing Metadata authoring handles Data Sources, bindings and validation.
- Added design workflow scenarios and structural verification for export boundaries, capability gaps, dataset completeness and safe integration.

### Changed
- Routed external design handoffs through `horizon-design` while keeping direct platform edits and Workspace execution with `horizon-metadata-authoring`.
- Documented Design Brief and Design Guide terminology, avoiding confusion with platform Packages.
- Synced `VERSION` and every skill metadata version to `1.6.0`.

## v1.5.6

### Added
- Added `horizon-metadata-authoring` guidance on Structure navigation icons: a navigation `icon` is any well-formed Iconify code `prefix:name` (shape only, no existence check), prefer codes the UI can render, legacy hyphenated forms such as `mdi-account-tie` are refused with `icon_not_found`, and the exact format and route come from current Discovery.

## v1.5.5

### Changed
- Clarified Discovery-grounded public/private Asset access: directly fetchable public URLs, expiring private URLs, no Horizon credentials on object requests, unchanged Core authority and truthful soft-delete/purge limits.

## v1.5.4

### Added
- Added `horizon-runtime` guidance on explaining missing visibility with Authorization Diagnosis, including `outside_scope` for records not linked on the acting User and routing rule changes to a human HSA or HSC.
- Added `horizon-metadata-authoring` guidance that User Relations such as `clients` are ordinary User Metadata an Agent may author in a Workspace, while the Access Scope rule that uses them is configured by a human HSA or HSC.
- Added `horizon` guidance on Profile sign-in applications: every Profile lists the applications where its holders sign in or `none` for Integration-only Profiles, HSA and HSC are never restricted, a legacy Profile allows every application until saved, only a human HSA or HSC changes the list, and an application refusal looks like wrong credentials so it is explained through the security audit by a human HSA or HSC. The list comes from the Profile read in current Discovery.
- Added `horizon` guidance on applications versus Integrations: applications are where Users sign in, an Integration is a system's own server access with its own Profile, a system needing both registers one of each with the key only on its server and its own signed-in User check, and registering applications is a human HSA or HSC task. Registered applications come from current Platform Setup.
- Added same-root Relation modeling guidance and draft-parent option and ineligible-link guidance.
- Added guidance for choosing an Owned Relation versus a Reference Relation to an already-owned Secondary target, including source-capability authorization and cross-root display visibility.
- Added runtime guidance that Reference Relations to Secondary targets link and read through the same current affordances while preserving the target's owner and lifecycle.
- Added number Field View guidance to `horizon-metadata-authoring`: `rating` for a whole-number 1–5 score set by clicking, `integer` for counts or unbounded numbers, and `enum` for named levels. Value limits and view lists come from current Discovery.

### Changed
- Synced `VERSION` and every skill's metadata version to `1.5.4`.

## v1.5.3

### Added
- Added change-history attribution guidance: report an Integration Actor as a machine integration "via <Integration label>" rather than a User, never infer a responsible User from it, and treat Integration management as human-only for HSA and HSC Users. Executable routes and Actor shapes come from current Discovery.
- Added Structure header guidance to Dashboard and Widget authoring covering shared-header reuse, per-Structure ownership of inputs, bindings and sticky setting, related-instance header selection, reserved instance context, exactly-one native navigation marker, content-driven height, and standard-header fallback. Executable routes and schemas come from current Discovery.
- Added header dataset guidance for explicit instance binding: identity and stored-Field selectors versus deliberately Structure-wide comparisons, and each dataset reading the displayed instance's own Data Scope. Executable selector shapes come from current Discovery.
- Added mock-first Structure header review: optional data contracts carry layout fixtures that Workspace preview supplies for unbound datasets, without hard-coded demo values in Widget scripts, and later bindings replace them without a Widget change. The exact preview rule comes from current Discovery.
- Added a task routing table to `horizon-metadata-authoring` so focused tasks read only the sections they need.
- Added a compact plan summary for presentation-only changes to `horizon-interview`.
- Added Widget theme guidance: use the published theme tokens with fallbacks, derive tints from them, and check contrast in light and dark mode.
- Added Structure header navigation alignment guidance: tune the native tab bar only through its published contract and never compensate for platform spacing with fixed offsets.
- Added Workspace Activity note guidance: write handoff notes through the discovered note affordance, keep them concise and free of sensitive data, treat them as informational without effect on Metadata, review state or concurrency, and report a withheld affordance instead of inventing a route.
- Added Workspace discard guidance: discard a throwaway Workspace only through a discovered discard affordance with any reported Test cleanup confirmed, otherwise report it as remaining for an eligible human, and warn User before creating an experiment Workspace whose cleanup needs that step.
- Added pre-existing validation issue guidance: separate issues the proposal introduced from issues already present by comparing their locations with the Workspace diff, resolve those in scope, and report out-of-scope ones as blocking until User decides.
- Added catalog create affordance guidance: Structure, Widget, Package and Workspace catalogs advertise a top-level create affordance that Agents follow instead of guessing a route; an unavailable create reports its Discovery reason and is not attempted, and an absent create means no privilege to create there. Executable routes and availability come from current Discovery.

### Changed
- SMTP setup guidance covers removing a saved definition through the discovered replace affordance, which takes the complete list, keeping disabling as the way to stop using one.
- Errors are judged by the HTTP status the CLI reports rather than its exit status alone.
- Workspace creation supplies every schema-required property, with neutral presentation choices named in the handoff.
- Updates send a revision or other concurrency value only where the update contract declares one.
- The default locale comes from the shared localized-text schema when it states one, with Platform Setup as the fallback, and localized updates send the complete value with preserved translations unless the schema states that partial values merge.
- Added narrow Structure authoring reads: request only the advertised detail sections a task needs, relying on the always-included identity and revision, and fall back to the full detail only when no sections are advertised or the task spans the Structure.
- Clarified that Workspace preview supplies Widget mocks only for unbound datasets, never replaces bound, failed or empty results, and never reaches Published context.
- Structure header preview evidence now comes from runtime Structure Discovery for a displayed instance, and Widget mock review names the preview surface actually observed instead of requiring a standalone preview.
- Extended Structure header guidance across the full cross-Package usage set, incompatible shared changes, impact acknowledgement, standard-header restoration, Workspace validation and handoff, synchronization, Package transport, and Rollback read-back.

## v1.5.2

### Added
- Added Dashboard authoring guidance for choosing one or multiple Widget placements based on reuse, data contracts, and interactions; completing Page composition; and distinguishing mock-first Workspace review from live-bound published data.
- Added guidance and scenarios for converting a complete supplied HTML dashboard into exactly one Widget, preserving embedded records as mock-only data, and leaving fixed presentation out of placement inputs.
- Added guidance and scenarios for updating existing Widgets through their discovered update affordance while preserving identity and unrelated fields.
- Added Workspace-context Discovery refresh and verification before following Dashboard authoring links, plus explicit separation of Published listings from Workspace authoring affordances.

### Changed
- Routed detailed Dashboard and Widget composition workflows into `references/dashboard-and-widgets.md` and strengthened authoring completion criteria for saved placements, bindings, and preview evidence.
- Expanded verification to cover new Dashboard/Widget scenarios and reference guidance.
- Synced `VERSION` and every skill's metadata version to `1.5.2`.

## v1.5.1

### Added
- Added Dashboard presentation authoring and runtime scenarios for preserved Page/View/Node trees, reusable Widgets, explicit entry Page selection, independent source refusals and scoped queries, discovered validation/submission, and human Publication.
- Added Discovery-grounded Dashboard guidance and scenarios for Package ownership, stable identity and translations, Installation-wide default proposals, complete Workspace diffs, human Publication, and independent Dashboard/source Structure authority.
- Added Process Definition scenarios for localized-label edits with stable references, selective JSON starter completion, authored-draft preservation after starter changes, and mutually exclusive Mutation value sources.
- Added structural verification for the new authoring guidance and scenarios, and consistent skill-set metadata versions.

### Changed
- Added Discovery-grounded Dashboard removal guidance covering explicit target intent, default impact, Workspace read-back, preserved unrelated metadata and human Publication.
- Routed Dashboard proposals to Metadata authoring and authorized inspection to runtime; unavailable authoring and defaults remain explicit refusals.
- Clarified JSON starters as independent per-property draft scaffolds: select only needed parts, complete declared references, verify defaults against User intent, and preserve authored configuration.
- Clarified direct Field mappings versus prepared object results for Mutation authoring, one value source per operation, and creation versus update target requirements.
- Distinguished Query cardinality and supported extraction from Script object/array results; unsupported whole-object extraction cannot silently select the first row.
- Sharpened prior-Condition guard references and localized-label readback without changing stable identities, authored translations or behavior.
- Synced `VERSION` and every skill's metadata version to `1.5.1`.

## v1.5.0

### Added
- Added Discovery-grounded JSON starter guidance: complete current draft scaffolds, validate proposals, preserve authored configuration, and respect mutually exclusive choices.
- Added Discovery-grounded operation label and guard guidance: stable codes versus localized presentation, persisted readback, discovered run-or-skip behavior, and explicit skipped-output dependencies.
- Added Discovery-grounded SMTP setup and testing guidance: preserve existing definitions and secrets, save the agreed server, test only to an authorized recipient through the shared notification sender, respect external-send and context limits, and report storage, provider acceptance and inbox receipt separately.
- Added Discovery-grounded integrated periodic-process proof guidance and scenarios: truthful partial committed-effect and delivery summaries, exact response membership across recovery, processed-work exclusion versus active overlap, independent bulk Actions, scoped oversight, recurring and watched-change evidence, and equivalent Test exercise with preserved fixtures and requester attribution.
- Added Discovery-grounded terminal Test execution purge guidance and scenarios: permanent target-specific intent, administrative authority and current availability, race refusals and safe recovery, retained fixtures and committed effects, compact deletion accountability, stale-work verification and list cleanup.
- Added Discovery-grounded watched Business Data trigger guidance and scenarios: transitions versus existing state, supported attribute and matching-policy discovery, explicit committed Test exercises, original-event and definition-snapshot evidence, idempotent admission, truthful Actor and initiator provenance, bounded causal stops, and separate notification retry and business repetition.
- Added Discovery-grounded recurring schedule guidance and scenarios: business cadence and start anchors, saved-timezone and next-occurrence readback, discovered daylight-saving and short-month policies, safe edits with retained history and accepted snapshots, independent unresolved-occurrence inspection, and durable advancement verification after restart or concurrent retry.
- Added Discovery-grounded one-time scheduling guidance and scenarios: explicit local time and timezone with converted-instant readback, durable intent versus accepted execution, System provenance, inactive Workspace schedules with explicit Test exercise, protected-input refusals, conservative overdue handling, and inspection before restart or repeat decisions.
- Added Discovery-grounded Workspace process-exercise guidance: effective-definition and eligible-participant discovery, explicit Test-scope runs without fallback, logical-initiator selection with retained requester provenance, contained delivery and Workspace-gated requests, explicit-only automation, and failure and refusal reporting with restart and retry confirmation.
- Added Discovery-grounded cancellation guidance: administrative privilege discovery and stable refusals, confirmed intent before stopping queued work or invalidating pending requests, honest stopping versus finished reporting, retained committed effects, persistence across restart, and no replacement execution for deliberately stopped work.
- Added Discovery-grounded Test User fixture guidance for intentional recipients, authorized human preparation, meaningful refusals, unchanged business authority and safe recovery after eligibility changes.
- Added Discovery-grounded request reassignment and deadline-recovery guidance: confirm administrative intent and replacement eligibility, preserve current-assignee privacy and durable race winners, and distinguish overdue work and explicit non-response outcomes from User answers or approval.
- Added Discovery-grounded guidance and scenarios for exact response-wait membership, separate generation and completion evidence, early answers, restart and concurrent continuation checks, and explicit empty or partial-generation outcomes.
- Added Discovery-grounded Human Interaction guidance for explicit responsibility and response meaning, assigned request authority, authenticated responder/Agent provenance, safe contextual access, durable acceptance, and retry versus stale-response recovery.
- Added Discovery-grounded process notification guidance for recipient/content bindings, explicit email configuration, safe Test checks, independent channel outcomes, recipient-owned inbox recovery, and honest provider acceptance.
- Added Discovery-grounded guidance and scenarios for coordinated fan-out: bounded iteration work, continue or stop intent, stable admitted selection, explicit empty and partial outcomes, retained committed effects, and same-instance recovery without repeating completed work.
- Added Discovery-grounded guidance and scenarios for transformed Business Data effects, declared target authority, committed identities, Relation ownership and nested creation, contained refusals, durable recovery, and independent automation attribution.
- Added Discovery-grounded guidance for Process Data Source selection and bounded transformations, declared downstream results, empty and failed selections, persisted-output recovery, referenced Metadata changes, and untrusted HTML.
- Added Discovery-grounded guidance for ordered conditional Process Definitions, declared prior outputs, skipped dependencies, partial commits, and durable recovery.
- Added guidance and scenarios for independent Action starts over an explicit selection: bounded dispatch, partial acceptance, progress tracking, stopping remaining dispatch, transport uncertainty, and coordinated fan-out intent.
- Added Discovery-grounded guidance for selecting active-execution protection inputs, respecting admission conflicts, and distinguishing operation recovery from new starts and permanent business uniqueness.

### Changed
- Clarified incremental Process Definition authoring: save an unfinished identity-only draft when Discovery permits it, preserve its incomplete state, and add valid operations before Workspace validation and human Publication.
- SMTP registration now follows an explicit register → test → User feedback and receipt-confirmation request → persist acknowledgment sequence, with a wait for the User’s confirmation before marking the setup as tested.
- SMTP setup guidance now records receipt acknowledgment only after explicit recipient confirmation, verifies canonical persistence, and treats confirmation as stale after settings or credential changes.
- Clarified that SMTP administration tests Installation-wide saved settings independently of the author’s selected Workspace when current Discovery permits the check; Process external-effect restrictions remain separate.
- Horizon routing and runtime skill discovery now include Installation SMTP configuration and delivery checks.
- Completed Automation-layer process guidance across routing, interviews, plans, authoring and runtime: preserve settled layer scope, reuse suitable definitions, model recurring summary alerts as scheduled selection and notification, honor unavailable administrative controls, and exercise narrow Test User references and authenticated responses through current Discovery. Extended behavioral scenarios for supported, missing and restricted Installations.
- Expanded Discovery-grounded schedule recovery guidance and scenarios: explicit missed-work intent, discovered lateness tolerance, retained per-occurrence history, latest-only catch-up, audited administrative Run now and Skip decisions, current eligibility refusals, durable race winners, and accepted execution failure versus start problems.
- Process inspection now distinguishes generated requests, outstanding human responses and final completion, preserving accepted answers and the admitted execution during recovery.
- Completed Discovery-grounded Process Definition routing, reuse and authoring, definition-owned Action bindings, direct-run retry safety, and execution provenance guidance. Added scenarios for authoring, execution, delegation, protection, and missing or unavailable support.
- Runtime guidance covers authorized Process Instance summaries, delegated oversight limits, context containment, linked Business Data authority, and durable refresh after missed live notices.
- Runtime guidance covers process-backed Action delegation, server-bound inputs, accepted versus completed work, and ambiguous-start retry safety using current Discovery.
- Synced `VERSION` and every skill's metadata version to `1.5.0`.

## v1.4.0

### Added
- Added three-layer Metadata planning guidance (Data Modeling → Visualization → Automation), Discovery-grounded relationship mapping, Page placement defaults, and explicit `no configuration needed` outcomes.
- Added per-Structure Create/List/Details placement recommendations, reviewable plan summaries, execution/session guidance, approved-plan lookup and resume, and skill-set usage guidance for approval and handoff.
- Added Discovery-grounded Test scenario validation: reuse suitable Test instances, create only minimal missing fixtures, cover runtime behavior and capability limits, and keep Real Business Instances read-only. Documented fixture lifetime and shared Installation-wide scope.

### Changed
- Clarified interview gates: inspect Discovery before asking questions, recheck between rounds, ask only unresolved decisions, and proceed to plan summary when no clarification is needed. Plans and mutations require approval.
- Made usable Create/List/Details Pages part of new-Structure completion. Configure generated Pages through supported update affordances; verify returned Views and required nodes. List Pages use a table bound to the Structure's Data Source and stable node codes; keep Create Page reachable where applicable. Treat unresolved Workspace issues, including `default_nodes_required`, as blocking.
- Clarified Structure, Field, Relation, and Page defaults, including owned-child navigation and Create/List field guidance.
- Require numbered verified Installation choices, verbatim Discovery authoring links, stopping on request/CLI errors, and reading default language and currency from Platform Setup.
- Synced `VERSION` and every skill's metadata version to `1.4.0`.

## v1.3.1

### Added
- Added Metadata authoring conventions: resolve `defaultLocale` through Discovery Platform Setup, provide required default-locale text, translate only when meaning is known, prefer `snake_case` for new codes, and preserve contract-defined identifiers.

## v1.3.0

### Added
- Added `horizon-interview` for planning unclear, complex, bulk, relational, destructive, and cross-surface work.
- Added local redacted plans at `.hrz/<customer-code>/<installation-code>/<feature-slug>/implementation-plan.md`, with approval gates and purge guidance.
- Added Business Data mutation confirmation and scope-change reapproval rules.

### Changed
- Updated Horizon routing, authoring, and runtime skills to require approved plans for complex work.

## v1.2.2

### Added
- Added Horizon bootstrap error reporting: relay error status and message as-is, stop, and do not retry with workarounds or guessed variants.

## v1.2.1

### Added
- Added CLI-only file transfer for Business Data and Metadata assets, plus a black-box asset-upload scenario.

### Changed
- Updated Widget authoring guidance for reuse, binding, preview, usage repair, review handoff, assets, typography, layout, visibility, governance, and publication boundaries.
- Added a black-box Widget authoring scenario.

## v1.1.0

### Added
- Added read-only `horizon-ask-for-guidance` support for Horizon Metadata architecture decisions.
- Added guidance for choosing Fields, Structures, Relations, and platform Users; explaining Installation-specific Metadata and authorization; and treating executable Metadata as authoritative.
- Added evidence, uncertainty, human-gate, safe-next-step, and Horizon CLI update guidance.

### Changed
- Clarified that guidance remains read-only and routes Metadata and runtime mutations to dedicated skills.
- Standardized release titles to use version tags directly, such as `v1.1.0`.
