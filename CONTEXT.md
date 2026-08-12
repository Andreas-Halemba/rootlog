# Rootlog
Rootlog erfasst und untersucht AI-assistierte Engineering-Learnings und Failures als gemeinsam nutzbares Wissen.

## Language
**Rootlog Account**:
A locally managed user identity whose verified email address ends with `@iu.org` and which is eligible to access Rootlog.
_Avoid_: SSO user, Okta user

**Verified Email**:
A Rootlog Account email address confirmed through Rootlog's email-verification flow; verification is required before access or MCP Token issuance.
_Avoid_: registration email, login email

**MCP Token**:
A personal, non-expiring, manually revocable bearer credential issued to exactly one verified Rootlog Account and sent by remote MCP clients as `Authorization: Bearer <token>`; Rootlog stores only its secure hash and non-secret lifecycle metadata.
_Avoid_: shared API key, agent token

**Caller**:
The Rootlog Account attributed to an MCP call through the presented MCP Token.
_Avoid_: agent, client

**AI Host**:
An external AI application that connects to Rootlog through MCP and invokes its tools.
_Avoid_: user, caller

**Default Team**:
The shared Team automatically assigned to every Rootlog Account after email verification; it is the initial collaboration scope until an account is assigned to a specific Team.
_Avoid_: organization, personal team

**Team**:
A collaboration and visibility scope to which Rootlog Accounts may be assigned and under which Learnings and Investigations are grouped. New Investigations are visible to their selected Team by default.
_Avoid_: repository, project

**Event Record**:
The immutable, timestamped record of what a Caller submitted as having happened, including its approved context and provenance. A Quick Capture Event Record is private by default.
_Avoid_: learning, post-mortem

**Learning**:
The editable and expandable, Team-owned knowledge derived from one or more Event Records. Every member of its Team may refine, archive, or restore it; Rootlog preserves its revision history without changing referenced Event Records.
_Avoid_: event record, raw submission, author-owned note

**Learning Contributor**:
A Team member who creates, edits, or extends a Learning. Contributors are named and timestamped in its accessible Team revision history to support discussion, but do not become approval bottlenecks or performance metrics.
_Avoid_: learning owner, approver

**Working Investigation**:
A Team-visible, collaboratively editable Investigation before publication. Team members directly contribute typed statements and revise synthesized content; any accessible Team member can explicitly publish an immutable post-mortem revision.
_Avoid_: owner-controlled draft, unversioned report

**Archived Learning**:
A soft-deleted Learning that is hidden from normal views but remains restorable by a member of its Team or an Administrator. Archiving never changes its Event Records or revision history.
_Avoid_: permanently deleted learning, erased learning

**Team Member**:
A Rootlog Account with access to a Team. Team Members collaborate as peers: they can contribute, revise, publish, archive, and restore accessible Team-owned knowledge without a Lead or Investigation Owner approval gate.
_Avoid_: lead, investigation owner, approver

**Administrator**:
A Rootlog Account permitted to manage Rootlog access, Teams, and administrative overrides, including editing or archiving any Learning.
_Avoid_: moderator, reviewer
