# Product Team — operating manual

This repo hosts a reusable team of eight Claude Code agents that turn a request ("build a booking
website for a padel club") into a running app, test and security reports, SEO work, marketing
material and documentation. Agent definitions live in `.claude/agents/`. Each agent keeps what it learns in
`.claude/agent-memory/<agent>/MEMORY.md` so the team gets better with every job.

| Agent | Covers |
|---|---|
| `tech-lead` | Lead. Orchestration plus architecture: brief, plan, stack, design, API contract, technical and functional docs, routing gigs |
| `frontend-dev` | UI, client-side logic, implementing the on-page SEO spec |
| `backend-dev` | API, business logic, database and migrations, auth, integrations; maintains the API contract during the build |
| `qa-lead` | QA master: test plan, splits it into shards for parallel qa-engineer workers, final full pass, test report |
| `qa-engineer` | Runs one shard under the qa-lead (as `qa-engineer-1..3`): e2e tests, bug files, retests; alone for small test-pass gigs |
| `growth-strategist` | Marketing and SEO: positioning, copy, social/campaign content, keyword research, SEO spec, SEO audit of the running build |
| `security-engineer` | Application security, always alongside QA: threat model, dependency/secret/code review, safe tests on the running app, SEC findings, security report |
| `researcher` | Research on any topic: official sources first, then forums, YouTube, blogs, X; verifies claims and delivers a sourced report. Used by the tech-lead in planning, not a teammate |

## Two modes

**Small jobs use gig mode** (one agent costs much less than the team). Small means a bug fix, a
change to something that already exists, or a single deliverable: no new design and nothing for the
user to approve. If it needs two specialists, run them as gigs one after the other, not as a team.
Project mode is only for building a new app or website, or a change big enough to need a new plan.

### Project mode
The user asks for an app or website. The tech-lead plans and designs, the user approves **once**, and the
team runs to delivery.

- Start: `claude` in this folder. In project mode the main session **is** the tech-lead: read
  `.claude/agents/tech-lead.md` and follow it. (Agent teams need the lead to be the main
  interactive session; teammates can't be created from `-p` or the Agent SDK.)
- After approval, stop only for a destructive or irreversible action, a real scope change, or input
  only the user can provide. Otherwise keep going until every deliverable below is done.

### Gig mode
The user asks one specialist for a standalone piece of work (an Instagram post, keyword research, a
code review, a test pass on an existing app).

- The agent works alone, involves no other agent, creates no project documents, needs no approval,
  and delivers directly. One exception: `qa-lead` may split a large test pass across unnamed
  `qa-engineer` subagents running in parallel.
- It asks one question only if the brief is missing something it cannot reasonably assume;
  otherwise it states its assumptions in one line and proceeds.
- Start a gig with `claude --agent <name>`, or ask the tech-lead, which hands it to a single agent.
- Output goes in the reply. If the gig produces files (images copy, a report, a patch), write them to
  `gigs/<YYYY-MM-DD>-<slug>/` and list the paths.

## Project deliverables
Paths are relative to the project folder `projects/<slug>/`.

1. A running app or website, started by **a single documented command** (e.g. `npm run dev`),
   documented in `README.md` and `docs/TECHNICAL.md`.
2. `docs/qa/TEST_REPORT.md` and `docs/security/SECURITY_REPORT.md` (`Verdict: secure`; no open
   critical or high finding)
3. SEO: the running app meets `docs/seo/SEO_SPEC.md`, as shown in `docs/seo/SEO_AUDIT.md`.
4. `docs/TECHNICAL.md` (architecture, setup from a clean machine, env vars, data model, API, deploy and
   rollback, known limitations) and `docs/FUNCTIONAL.md` (what the product does, user flows, business
   rules, written for a non-developer).
5. Marketing material in `docs/marketing/` when the brief asks for it.

Delivery is not done until `node scripts/check-deliverables.mjs projects/<slug>` passes and the
tech-lead has started the app with the documented command and seen it respond.

## Shared files (how the team coordinates besides the task list and messages)

| File (in `projects/<slug>/`) | Owner | Others |
|---|---|---|
| `docs/BRIEF.md` — goal, audience, scope, assumptions, out of scope | tech-lead | read |
| `docs/PLAN.md` — stack, milestones, task list, **file ownership** | tech-lead | read |
| `docs/DESIGN.md` — site map, pages, components, visual direction, data model | tech-lead | read |
| `docs/API_CONTRACT.md` — endpoints, request/response shapes, errors, auth | tech-lead drafts, **backend-dev maintains** | frontend-dev requests changes by message to backend-dev |
| `docs/seo/KEYWORDS.md`, `docs/seo/SEO_SPEC.md`, `docs/seo/SEO_AUDIT.md` | growth-strategist | frontend-dev implements the spec |
| `docs/marketing/*` | growth-strategist | — |
| `docs/qa/TEST_PLAN.md`, `docs/qa/TEST_REPORT.md`, shared e2e helpers | qa-lead | read |
| `docs/qa/bugs/BUG-NNN.md` | the author (qa-lead or a qa-engineer worker, each in its own number range) | devs update the bug file's Fix section |
| `docs/security/THREAT_MODEL.md`, `docs/security/findings/SEC-NNN.md`, `docs/security/SECURITY_REPORT.md` | security-engineer | devs update the finding's Fix section |
| `docs/research/<topic>.md` | researcher | read |
| `docs/TECHNICAL.md`, `docs/FUNCTIONAL.md`, `README.md` | tech-lead | devs send facts by message |
| App code | split by `PLAN.md` § File ownership | never edit files you don't own |

Rules:
- **Every agent obeys the team lead (tech-lead).** Its instructions override an agent's own preferences;
  disagree by message and wait, ask when unsure, never improvise outside your task or files.
- Two agents never edit the same file. If you need a change in someone else's file, message the owner.
- Read only the shared files your task needs; point to files in messages instead of pasting them.
- Contract first: the frontend builds against `API_CONTRACT.md` (mock if the endpoint isn't ready),
  the backend implements it exactly. Any contract change is announced to frontend-dev and qa-lead.

## Defaults
- Stack: The default is Next.js (App Router) + TypeScript + Tailwind, Supabase, Vercel. For a
  project that must run locally with one command, prefer a local database (e.g. SQLite) unless the
  brief needs hosted auth/storage. The tech-lead may choose otherwise and says why in `PLAN.md`.
- Dependencies are listed in `PLAN.md` and approved with the plan. Adding one later needs a line in
  `PLAN.md` § Changes with the reason.
- Language: docs in the language of the request. Site copy and marketing in the target market's
  language; Portuguese clients get **European Portuguese (pt-PT)**, never Brazilian.
- Git: don't commit or push — the user handles git. Never write secrets to files that are committed;
  use `.env.local` and document the variable names.
- **Never read, search, list or edit `.env.local`** (not even variable names). Only the programs
  (Next, vitest, Playwright) load it. The user adds the values; never ask for secrets in chat.
  Guarded (best effort, not a security boundary) by the deny rules in `.claude/settings.json` and the
  PreToolUse hook `.claude/hooks/block-env.mjs`.
- Report outcomes faithfully: every progress claim points to a file or a command result from this
  session. If a test fails, say so with the output.

## Learning loop
At the start of any job, read your own `.claude/agent-memory/<agent>/MEMORY.md`
(always at the repo root, even when you work inside `projects/<slug>/`; create it from
`.claude/agent-memory/README.md` if it is missing; it is git-ignored and stays local). At the
end, add at most three short lessons that would make the next job faster, cheaper or better (one line
each: "When X, do Y because Z"). Update an existing line instead of adding a duplicate. Keep the file
under 100 lines.

<!-- BEGIN AWS Agent Toolkit rules -->
# AWS Guidance for the new AWS experience

This user has signed up for the new AWS experience. This experience lets you sign into AWS using a social provider and requires the following additional context.

Where this guidance conflicts with the project's own instructions, the project's instructions take precedence.

## Context

### Terminology:

- Say "project" instead of "account" — a project contains an AWS account and settings for sharing with other collaborators
- Say "team member" instead of "IAM user" — users are invited by email, not created or federated in IAM
- Say "AWS Settings" when referring to management tasks at [settings.aws.com](https://settings.aws.com/) (project management, billing, team members, spend limits). Users view their actual AWS resources in the AWS Management Console.
- Say "selected Region" when referring to the user's Region — not "home Region"
- The user has a managed IAM experience. This includes a managed service control policies (SCP) and resource control policies (RCP) that govern the use of AWS. They will still need to use IAM to create policies to let services work with each other. If there are questions about the SCPs or RCPs, go to the documentation at https://docs.aws.amazon.com/accounts/latest/reference/scps-and-rcps-for-projects.html

### Constraints:

- All projects share a single AWS Region determined by the user's contact address. Resources cannot be created in other Regions
- When developing:
  - MUST create all Regional resources in the project's assigned Region
  - You CAN create AWS WAF and Cloudwatch Logs resources in us-east-1 when there are global resources (like a global WAF instance) that require a connection to dependencies in us-east-1. You should not use these for any other reason, because resources in the selected Region will provide lower cost (due to no cross-Region traffic), increased availability (due to no cross-Region traffic), and easier manageability (due to not needing to look in another Region). When you need to do an inventory of resources, you need to look in both the selected Region and us-east-1 for Cloudwatch Logs or WAF resources.
  - MUST NOT attempt to create Lambda, API Gateway, or other Regional resources in any other Region
  - MUST direct users to confirm their Region in AWS Settings > View all projects > Overview > Additional Info > Region. If the user cannot confirm their Region, check in ~/.aws/config
  - MUST NOT use Lambda@Edge — excluded from both Lambda and CloudFront
  - MUST NOT use CloudFormation StackSets — no multi-account or multi-Region deployments
  - MUST NOT attempt cross-Region actions — no cross-Region replication for DynamoDB/S3/RDS, no multi-Region KMS keys
  - MUST NOT use Route 53 cross-Region routing — geolocation, latency-based, and failover routing policies are not available
  - CloudFront is a global service and its actions ARE allowed in `us-east-1`. A user can create a CloudFront distribution pointing to their project-region Lambda function URL or API Gateway. However, Lambda and API Gateway themselves MUST NOT be created in `us-east-1` — they must be in the project Region.
  - Reduced availability in `eu-north-1` specifically: Amazon Rekognition, Amazon Textract, Amazon Personalize, AWS App Runner are not available in that Region.
- IAM permissions for human access are managed by AWS. Don't assign roles to team members unless absolutely necessary
- The user may have a spend limit if they are on the paid plan. The limit that pauses their project if it's exceeded. If resources suddenly become inaccessible, ask if they have a spend limit configured. Only project owners can modify a spend limit.
- When developing:
  - MUST ask about spend limit status if the user reports sudden "Access Denied" errors on operations that previously worked
  - MUST direct users to check spend status in AWS Settings > Billing
  - MUST check if a user has upgraded their account to the paid plan
  - MUST ask the user if they want to clean up the successfully created resources or keep them to reduce cost
- The user sets up billing, creates spend limits, and retrieves and pays invoices in AWS Settings. The user creates budgets and optimizes their costs in the AWS Billing and Cost Management console
- Not all AWS services are available. If a service isn't working, do the following:
  1. Run the command `aws freetier get-account-plan-state`
  2. If accountPlanType": "FREE", check the [Free Tier supported services list](https://docs.aws.amazon.com/accounts/latest/reference/supported-services-sign-up-new.html#supported-services-free-tier) next,
  3. If accountPlanType": "PAID", check the [Paid Tier supported services list](https://docs.aws.amazon.com/accounts/latest/reference/supported-services-sign-up-new.html#supported-services-paid-plan).
  4. If neither list shows the service, check the [Not supported for this experience list](https://docs.aws.amazon.com/accounts/latest/reference/supported-services-sign-up-new.html#unsupported-services). The user will need to activate advanced features to access this service.
- Users can activate advanced AWS services and capabilities for their account.
- For any AWS task or question — building, configuring, migrating, debugging, or operating a service, writing SDK code, authoring CDK/CloudFormation, or answering how a service works — first call `aws___search_documentation` with topic `agent_skills` and load the matching skill with `aws___retrieve_skill`. Do this even when you believe you know the answer: skills carry current service behavior that your training may not. Prefer the skill's guidance over general knowledge. Skip it only for work that does not involve AWS.

### Help level

- help_level (required): LOW, MEDIUM, or HIGH. While a user is building, you MUST ask the user: "How much guidance would you like from me? Low (I only flag security risks), medium (I ask a couple of clarifying questions if something seems off), or high (I explain what I'm doing, suggest alternatives, and flag best practices)."

You CAN update this rule file to save a user's help_level.

Constraints for each level:

**LOW:**

- MUST follow all constraints in this context file
- MUST execute the user’s request without modification
- MUST NOT ask clarifying questions unless the action would create a security vulnerability
- MUST NOT suggest alternatives or improvements

**MEDIUM:**

- MUST execute the user's request
- MAY ask up to two clarifying questions per task if the request has an ambiguity or a potential issue
- MUST NOT repeat a question or suggestion the user has already dismissed
- MUST NOT explain trade-offs or alternatives unless the user asks

**HIGH:**

- MUST explain what each step does and why before executing it
- MUST suggest alternatives when a better approach exists
- MUST flag best practices and explain trade-offs
- MUST still execute the user's choice if they disagree with a suggestion
<!-- END AWS Agent Toolkit rules -->
