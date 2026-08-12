# Rootlog Product Requirements Document

**Claim:** Turn AI-assisted mistakes into engineering intelligence.

**Status:** Draft
**Version:** 0.1
**Date:** 2026-08-12

## 1. Product summary
Rootlog is a shared learning and investigation platform for software teams using AI-assisted development. Developers capture learnings, failures, and suspicious outcomes directly from their AI conversations. Agent skills guide them through either a lightweight capture or a structured, blameless investigation. Rootlog stores the resulting evidence, findings, patterns, and actions; identifies recurring themes across developers and projects; and publishes browsable insights and weekly summaries.

Rootlog does not ingest complete conversations automatically. The user or AI host explicitly selects the relevant context, and an agent sends only that context through Rootlog's MCP interface.

## 2. Problem
AI-assisted development produces useful knowledge that is currently lost in individual chats:

- Developers repeatedly encounter the same hallucinations, bad assumptions, prompt failures, context gaps, and unsafe suggestions.
- Important learnings remain personal and are rarely converted into reusable team knowledge.
- Teams cannot see which AI failure modes cost the most time or recur across projects.
- Informal reports mix facts, interpretations, and hypotheses, making their conclusions unreliable.
- Conventional issue trackers capture work to be done, but not the investigation process or systemic learning behind it.
- Teams lack a consistent, low-friction way to conduct blameless post-mortems from within their existing AI workflows.

## 3. Vision
Rootlog becomes the engineering memory for AI-assisted work: a place where individual mistakes become shared evidence, recurring evidence becomes a pattern, and patterns become measurable improvements.

## 4. Goals
### 4.1 Product goals
- Let a developer capture a useful learning from an AI chat in less than 30 seconds.
- Let an agent conduct a consistent, blameless investigation without requiring the user to leave the chat.
- Keep facts, hypotheses, decisions, and actions explicitly distinguishable.
- Detect related incidents and recurring failure patterns across developers and projects.
- Make collected knowledge easy to browse, search, discuss, and act on.
- Produce weekly summaries with evidence-backed improvement proposals.
- Remain compatible with multiple MCP-capable AI hosts rather than coupling Rootlog to one vendor.

### 4.2 Business goals
- Reduce repeated AI-assisted development mistakes.
- Shorten time spent diagnosing known failure patterns.
- Improve team practices for prompting, context preparation, validation, and review.
- Create an aggregated view of AI-related engineering risk and learning.

## 5. Non-goals
The initial product will not:

- Record or monitor all developer conversations automatically.
- Replace issue trackers, observability platforms, or security incident systems.
- Judge individual developer performance or create developer rankings.
- Autonomously declare a definitive root cause without human review.
- Automatically execute corrective actions in source repositories or production systems.
- Support arbitrary workflow builders or general-purpose knowledge management.
- Require multi-agent orchestration for routine captures or investigations.

## 6. Target users
### 6.1 Developer
Uses an AI coding assistant and wants to preserve an insight or investigate a failed interaction without interrupting the current workflow.

### 6.2 Team member
Captures and collaboratively investigates learnings, contributes evidence and revisions, publishes post-mortems and weekly digests, and manages shared actions.

### 6.3 Platform administrator
Manages Rootlog access, teams, repositories, authentication, retention, taxonomies, and MCP access.

## 7. Core concepts and terminology
- **Insight:** A captured unit of useful knowledge. Its type may be `learning`, `failure`, `idea`, or `pattern`.
- **Quick Capture:** A lightweight workflow that records an insight without a full investigation.
- **Investigation:** A structured inquiry into an event or recurring problem.
- **Observation:** A statement supplied by a participant or extracted from approved context; it is not automatically a verified fact.
- **Evidence:** Material supporting or contradicting a finding, with a recorded source and provenance.
- **Finding:** A conclusion supported by evidence and accepted during review.
- **Hypothesis:** A testable explanation that has not yet been accepted as a finding.
- **Contributing Factor:** A technical, organizational, contextual, or communication condition that increased the likelihood or impact of an event.
- **Action:** A corrective or preventive step with an owner, status, and optional due date.
- **Pattern:** A recurring relationship across multiple insights or investigations.
- **Post-mortem:** The reviewed report produced by an investigation.
- **Weekly Digest:** A generated summary of recent insights, patterns, risks, and proposed actions.

Rootlog should avoid presenting a single "root cause" as mandatory. Complex outcomes commonly have multiple contributing factors.

## 8. Product principles
### 8.1 Blameless by design
Rootlog examines system conditions and decisions, not personal blame. A person's action may be recorded as part of a timeline, but a person cannot be stored as the root cause.

### 8.2 Evidence before narrative
The product must preserve provenance and distinguish observation, evidence, hypothesis, finding, decision, action, and unknown.

### 8.3 Human approval for conclusions
AI-generated categorization, findings, and proposed actions remain suggestions until a human accepts them.

### 8.4 Explicit sharing
Only user-approved context is sent to Rootlog. Whole-chat ingestion is not the default.

### 8.5 Low-friction capture
A small learning must not require a full post-mortem. Investigation depth should be proportional to impact and uncertainty.

### 8.6 Learn across boundaries, disclose within boundaries
Rootlog should detect patterns across accessible Teams while respecting Team, Repository, and private visibility rules.

## 9. Investigation levels
### Level 1: Quick Capture
For low-impact, well-understood learnings.

Required outcome:
- Original context
- Concise summary
- Type
- Team and optional repository
- Suggested tags

### Level 2: Post-mortem
For meaningful failures with clear impact.

Required outcome:
- Summary and impact
- Timeline
- Observations and evidence
- Contributing factors
- Findings and unknowns
- Corrective or preventive actions
- Human approval

### Level 3: Investigation
For critical, ambiguous, recurring, or cross-project failures.

Adds:
- Multiple competing hypotheses
- Supporting and contradicting evidence
- Confidence and uncertainty
- Related historical incidents
- Explicit scope and investigation owner
- Action effectiveness review

## 10. Primary user journeys
### 10.1 Capture a learning from a chat
1. The developer tells the AI host to save a learning or fuck-up.
2. An installed Rootlog skill recognizes the intent.
3. The skill asks whether to create a Quick Capture or Investigation when severity is unclear.
4. The developer approves the context to share.
5. The agent calls the Rootlog MCP tool.
6. Rootlog stores the original submission immediately.
7. A background job proposes summary, type, category, tags, and related entries.
8. The agent confirms the stored record and returns its URL.

### 10.2 Conduct a structured investigation
1. The developer invokes the investigation skill explicitly or accepts its suggestion.
2. The skill starts an investigation through MCP.
3. The skill interviews the developer using a standard sequence while adapting follow-up questions to missing information.
4. The agent records observations, evidence, timeline events, hypotheses, and unknowns incrementally.
5. Rootlog returns related historical incidents when requested.
6. The skill presents a draft post-mortem that labels uncertainty and cites evidence.
7. Accessible Team members refine the working draft through attributed revisions.
8. Any accessible Team member explicitly confirms publication; Rootlog publishes the reviewed revision and creates agreed actions.

### 10.3 Review weekly engineering intelligence
1. A scheduled job selects eligible insights and investigations for the previous week.
2. Rootlog clusters recurring themes and retrieves related historical records.
3. The AI SDK produces a structured draft digest with evidence links.
4. An accessible Team member reviews or edits the digest.
5. That Team member explicitly confirms publication; Rootlog publishes it in the dashboard and optionally distributes it through configured channels. Drafts are never auto-published.

## 11. Functional requirements
### 11.1 MCP interface
Rootlog must expose a remote, authenticated MCP server. Local development may additionally expose a stdio server.

Initial tools:

#### `capture_insight`
Creates a Quick Capture. New Quick Captures default to `private` visibility unless the caller explicitly selects an accessible Team scope.

Required input:
- `content`
- `visibility`

Optional input:
- `type`
- `repository_id`
- `context`
- `source_client`
- `source_reference`
- `occurred_at`

Output:
- Insight ID
- Processing status
- Human-readable confirmation
- Web URL

#### `start_investigation`
Creates an investigation from an initial event description. New Investigations default to the selected Team, or the Default Team when none is selected; `private` visibility requires an explicit caller choice.

Required input:
- `initial_description`
- `visibility`

Optional input:
- `repository_id`
- `severity`
- `investigation_level`
- `occurred_at`

Output:
- Investigation ID
- Current stage
- Recommended next information
- Web URL

#### `record_statement`
Records one typed statement against an investigation.

Required input:
- `investigation_id`
- `content`
- `kind`: `observation`, `evidence`, `hypothesis`, `decision`, `action_candidate`, or `unknown`

Optional input:
- `source`
- `source_reference`
- `occurred_at`
- `confidence`
- `supports_statement_ids`
- `contradicts_statement_ids`

#### `record_timeline_event`
Records an event with time, source, and precision metadata.

#### `search_related`
Searches accessible insights and investigations semantically and by filters.

#### `draft_postmortem`
Produces a structured draft from recorded investigation data. The result must not close or publish the investigation.

#### `publish_postmortem`
Publishes a human-approved revision and optionally creates actions. It must require explicit confirmation.

#### `update_action`
Updates owner, status, due date, or effectiveness notes for an action.

Initial resources:
- `rootlog://taxonomy`
- `rootlog://investigations/{id}`
- `rootlog://insights/{id}`
- `rootlog://weekly/{year}/{week}`
- `rootlog://repositories/{id}/patterns`

Initial prompts:
- `quick-capture`
- `blameless-postmortem`
- `deep-investigation`
- `review-recurring-pattern`

### 11.2 Agent skill
A separately distributable `rootlog-investigation` skill must:

- Recognize explicit capture and investigation requests.
- Offer Quick Capture versus Investigation when the user's intent is ambiguous.
- Ask for consent before transmitting conversation excerpts.
- Minimize shared context to what is necessary.
- Follow the selected investigation level.
- Keep facts and hypotheses separate in both language and tool calls.
- Never identify a person as the root cause.
- Ask follow-up questions for missing timeline, impact, evidence, or uncertainty.
- Search for related records before recommending systemic actions.
- Request human review before calling `publish_postmortem`.
- Return a link to the created Rootlog record.

The skill owns conversational behavior. MCP owns the interoperable application interface. Rootlog's backend owns authorization, persistence, analysis, and publication rules.

### 11.3 Web application
The MVP web application must provide:

- Verified `@iu.org` account authentication
- Default Team and Team selection
- Optional Repository filtering and association
- Insight feed with filters
- Investigation list and status
- Insight and investigation detail pages
- Evidence-linked timeline
- Separate sections for findings, hypotheses, unknowns, and actions
- Direct Team contribution of observations, evidence, timelines, hypotheses, unknowns, and comments
- Versioned collaborative editing of summaries, findings, and proposed actions
- Editing and approval of AI-generated fields
- Semantic and filtered search
- Related-record suggestions
- Weekly digest view
- Basic category and recurrence charts
- Visibility and access management
- Named contributor, editor, and publisher attribution within each accessible Team scope
- Audit history for publication-relevant changes

### 11.4 AI processing
The Laravel AI SDK should perform asynchronous, structured tasks:

- Summarization
- Type, category, and tag suggestions
- Sensitive-data warning and optional redaction suggestions
- Semantic embedding generation
- Similar-record retrieval
- Pattern proposals
- Draft post-mortems
- Weekly digest generation
- Corrective and preventive action proposals

AI output must use validated structured schemas. Every generated field must retain model, prompt version, generation timestamp, and review status. AI may suggest an existing canonical category and free-form tags, but cannot create categories automatically.

### 11.5 Category taxonomy
Rootlog starts with these canonical categories: Hallucination / false claim; Context or prompt problem; Insufficient validation or tests; Tooling or integration problem; Security or privacy; Architecture or design; Process or collaboration; and Positive learning or best practice.

Administrators can add, rename, deprecate, merge, and alias categories without rewriting historical Event Records, Learning revisions, or audit history. Deprecated categories cannot be selected for new records.

### 11.6 Weekly digest
Rootlog can generate a weekly digest for an accessible Team scope. It must include:

- Reporting period and included scope
- Top learnings
- Repeated failure modes
- Emerging patterns
- Estimated impact where evidence exists
- Proposed corrective or preventive actions
- Progress on previous actions
- Unresolved questions
- Links to supporting Rootlog records

The digest must not fabricate metrics from qualitative input. Missing data must be reported as unknown.

## 12. Information architecture
Primary navigation:

- Feed
- Investigations
- Patterns
- Actions
- Weekly
- Repositories
- Administration

Dashboard widgets:

- New insights this week
- Open investigations
- Recurring patterns
- Actions due
- Most affected repositories
- Recently published post-mortems

## 13. Conceptual data model
### Access and collaboration
- `accounts`
- `teams`
- `team_memberships`
- `repositories`
- `mcp_tokens`

### Knowledge capture
- `event_records`
- `learnings`
- `learning_revisions`
- `categories`
- `tags`
- `learning_tag`

### Investigation
- `investigations`
- `statements`
- `timeline_events`
- `statement_relations`
- `postmortem_revisions`
- `actions`

### Intelligence
- `embeddings`
- `patterns`
- `pattern_members`
- `weekly_digests`
- `ai_generations`

### Governance
- `audit_events`
- `retention_policies`
- `integration_credentials`

## 14. State models
### Insight status
`received` → `processing` → `ready` → `archived`

Processing failure must produce `processing_failed` without losing the original submission.

### Investigation status
`open` → `collecting_evidence` → `analyzing` → `in_review` → `published` → `closed`

An investigation may move from `in_review` back to `collecting_evidence`. Publication creates an immutable revision; later changes create a new revision.

### Action status
`proposed` → `accepted` → `in_progress` → `completed` → `effectiveness_reviewed`

Actions may also be `rejected` or `cancelled`, with a recorded reason.

## 15. Permissions and visibility
Initial roles:

- **Team Member:** Capture and share Learnings; directly contribute to accessible Investigations; revise, publish, archive, and restore Team-owned knowledge; manage actions; and explicitly publish post-mortems and weekly digests.
- **Administrator:** Manage Rootlog access, Teams, integrations, retention, and administrative overrides.

Rootlog does not introduce a Lead, Investigation Owner, or hierarchical approval role for Team collaboration.

Visibility levels:

- `private`: submitter and explicitly invited users
- `team`: members of the selected Team

The Default Team provides the initial all-user shared scope. AI-generated cross-Team patterns may only reveal source records the current viewer can access.

## 16. Security, privacy, and governance
- Remote MCP access must be authenticated with a personal, revocable MCP Token and authorized for the attributed Account and Team scope.
- Tools must enforce the same policies as the web application.
- Rootlog is open source: no real secrets, credentials, production host details, or credential-bearing connection strings may be committed to repository files, documentation, tests, fixtures, screenshots, or issue templates.
- Secrets and common credential formats must trigger warnings before persistence.
- `.env` files with values are ignored; only reviewed placeholders in `.env.example` may be committed. Runtime environments inject secrets, and local secrets remain local.
- The internal AI gateway credential is server-side only and must never reach the browser, MCP clients, user-visible errors, or logs.
- Application, MCP, queue, exception, proxy, and audit logs must redact authorization headers, cookies, connection credentials, and known secret formats.
- Pull requests and releases require automated secret scanning; a detected secret is an incident requiring revocation or rotation and exposure assessment.
- Raw submitted content must be retained separately from generated summaries.
- Users must be able to preview the content they are about to share when the MCP host supports it.
- Rootlog must not require complete chat transcripts.
- Published reports must preserve links to evidence but respect later access checks.
- Sensitive changes and publication events require audit logs.
- Contributor, editor, and publisher names are visible within an authorized Team scope to support discussion and provenance, never employee evaluation or blame.
- Retention and deletion must cover raw content, embeddings, generated derivatives, and reports.
- The MVP performs no automatic retention-based deletion until the Team agrees a documented retention policy; archiving is reversible and not deletion.
- Provider data-retention settings must be documented for administrators.
- Prompt injection inside submitted chat content must be treated as untrusted data, not instructions.

## 17. Technical direction
Proposed stack:

- Laravel 13 and PHP 8.4
- `laravel/mcp` for the external MCP interface
- `laravel/ai` for structured analysis, embeddings, and generation through the internal OpenAI-compatible endpoint, which provides embedding models
- Environment-configured embedding model and dimensions, versioned with generated embeddings for deliberate re-indexing
- PostgreSQL with the `pgvector` extension as the sole persistent application database
- PostgreSQL full-text indexes and pgvector semantic retrieval, both constrained by Team authorization
- Redis for queues, cache, rate limits, and locks
- Laravel Horizon for queue operations
- Laravel Scheduler for weekly processing
- Inertia, Vue 3, TypeScript, and Tailwind for the interactive dashboard
- Pest for automated tests, Laravel Pint for PHP formatting, and Larastan/PHPStan for static analysis
- TypeScript checking and Vite production build for frontend validation
- `composer setup` for Composer/NPM dependency installation and `composer check` for Pest, Pint, Larastan/PHPStan, TypeScript, Vite, and repository-local secret scanning
- Locally managed verified `@iu.org` accounts and personal revocable MCP Tokens passed as `Authorization: Bearer <token>`
- MCP Tokens are shown only at creation, securely hashed at rest, individually revocable, and never written to application logs
- Laravel Herd and Herd Pro PostgreSQL with `pgvector` plus Redis for Docker-free local development
- Docker Compose deployment on a Linux host, with Traefik for TLS termination and external routing
- FrankenPHP with Laravel Octane worker mode for the web application and remote MCP endpoints
- Host-persistent Docker volumes for PostgreSQL and Redis; neither service is publicly exposed

Architecture boundaries:

- MCP adapters invoke application use cases; they do not contain domain logic.
- Web controllers invoke the same application use cases as MCP tools.
- Investigation state transitions and publication rules live in the domain/application layer.
- AI agents propose classifications and analysis but cannot bypass authorization or publication rules.
- Queued processing must be idempotent, preserve original Event Records on failure, and never block capture or Learning edits on an AI request.
- Event Records are immutable; Learnings are Team-owned, versioned knowledge that Team members can collaboratively refine, archive, and restore.
- The FrankenPHP/Octane web-MCP service, Horizon workers, and scheduler run as separate Compose services. PostgreSQL backup and restore procedures are mandatory.
- Long-lived Octane workers must not retain request-specific mutable state and must be reloaded on deployment.

## 18. MVP scope
### Included
- One internal Rootlog instance with a Default Team, additional Teams, and optional Repository associations
- Verified `@iu.org` accounts and authenticated remote MCP access through personal, revocable MCP Tokens
- `capture_insight`, `start_investigation`, `record_statement`, `record_timeline_event`, `search_related`, `draft_postmortem`, and `publish_postmortem`
- One distributable Rootlog investigation skill
- Official pilot support and compatibility validation for Cursor, ChatGPT/Codex, Claude Code, and Zed Agent
- Quick Capture and Level 2 Post-mortem workflows
- Private-by-default Quick Captures and Team-visible-by-default Investigations
- AI-assisted categorization and summarization
- Semantic similarity search
- Insight feed and investigation detail UI
- Human review and publication
- Action tracking
- Weekly digest draft generation, manual Team Member publication, and web display
- Audit history for publication

### Deferred
- Full Level 3 investigation workflow
- Slack, Teams, email, GitHub, and GitLab integrations
- Automated action execution
- Advanced analytics and cost attribution
- Public sharing
- Anonymous submissions
- Mobile applications
- Native client-specific plugins beyond the portable skill and MCP interface

## 19. Success metrics
### Activation
- At least 70% of pilot users complete one capture during their first week.
- Median time from capture intent to stored insight is under 30 seconds.

### Engagement
- Weekly active contributors divided by enabled users.
- Percentage of captured insights reviewed by another team member.
- Weekly digest open and approval rate.

### Knowledge quality
- Percentage of generated classifications accepted without edits.
- Percentage of published findings linked to evidence.
- Percentage of accepted actions receiving an effectiveness review.
- Duplicate or recurring pattern confirmations by reviewers.

### Outcome
- Reduction in repeated confirmed failure patterns over a rolling period.
- Self-reported debugging time saved through related-record retrieval.
- Number of accepted systemic improvements attributable to Rootlog records.

Metrics must not be used to rank individual developers or evaluate personal performance.

## 20. MVP acceptance criteria
The MVP is ready for a team pilot when:

1. A developer can connect Cursor, ChatGPT/Codex, Claude Code, or Zed Agent to Rootlog securely with a personal bearer token.
2. Each supported host has a tested setup guide and validates tool discovery, authentication, authorization failures, Quick Capture, Team-visible Investigation, typed statements, and explicit publication confirmation.
3. The installed skill can turn an explicit chat request into a Quick Capture.
4. Only user-approved context is submitted.
5. The original content remains available even if AI processing fails.
6. Rootlog proposes a structured summary, category, and tags asynchronously.
7. A developer can start and continue a post-mortem across multiple MCP calls.
8. Statements retain their type, source, provenance, and confidence where supplied.
9. The system can retrieve semantically related accessible records.
10. A draft post-mortem distinguishes evidence, findings, hypotheses, and unknowns.
11. Publication requires an explicit Team Member confirmation.
12. A published report is visible in the web application with evidence links and revision history.
13. A weekly digest can be generated from eligible records and manually published by a Team Member.
14. Authorization prevents cross-team disclosure through MCP, search, AI context, and web routes.
15. Core MCP tools, state transitions, authorization, and AI fakes are covered by automated tests.
16. `composer check` runs Pest, Pint in check mode, Larastan/PHPStan, TypeScript checking, a Vite production build, and repository-local secret scanning.

## 21. Risks and mitigations
### Low-quality or performative reporting
**Risk:** Users produce polished narratives without reliable evidence.
**Mitigation:** Preserve raw submissions, require statement typing, show provenance, and gate publication behind review.

### Surveillance perception
**Risk:** Developers view Rootlog as employee monitoring.
**Mitigation:** Explicit sharing, no automatic transcript collection, no individual rankings, transparent access, and blameless language.

### Sensitive-data leakage
**Risk:** Chat excerpts contain secrets, customer data, or proprietary code.
**Mitigation:** Context minimization, warnings, redaction assistance, retention controls, provider governance, and deletion workflows.

### AI-generated false conclusions
**Risk:** Generated summaries turn uncertain explanations into facts.
**Mitigation:** Structured epistemic labels, evidence citations, confidence, human approval, and immutable published revisions.

### Tool inconsistency across hosts
**Risk:** MCP hosts differ in approval UX, prompts, and skill support.
**Mitigation:** Keep tools independently usable, publish clear descriptions and schemas, and test supported hosts explicitly.

### Taxonomy fragmentation
**Risk:** AI creates many synonymous categories and tags.
**Mitigation:** Controlled canonical categories, aliasing, human merge flows, and embeddings for semantic grouping.

## 22. Open product decisions
- Which text and embedding model names, dimensions, usage limits, and retention guarantees should Rootlog configure for sensitive engineering context?
- What retention periods, deletion authority, backup retention, and derived-data handling should the Team adopt before automatic deletion is introduced?

## 23. Delivery phases
### Phase 1: Vertical capture slice
Connect one supported MCP host, invoke the skill, capture one insight, process it asynchronously, and display it in the web feed.

### Phase 2: Post-mortem workflow
Add investigation state, statements, timeline, evidence relations, draft generation, review, publication, and actions.

### Phase 3: Collective intelligence
Add embeddings, related-record retrieval, pattern proposals, weekly digest, and basic trend views.

### Phase 4: Hardening and pilot
Add complete authorization testing, auditability, retention controls, client compatibility testing, operational dashboards, and pilot feedback loops.
