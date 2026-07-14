# OpsPilot AI

**Autonomous Enterprise Operations Agent**

> "A digital engineer that reasons across enterprise systems, gathers evidence, recommends actions, executes approved workflows, documents outcomes, and learns from every incident."

## Project Context

OpsPilot AI is designed for enterprise operations and data platform teams that support production workloads on **Databricks** and **AWS**. In the current operating model, users report issues by creating incidents in **ServiceNow** and assigning them to the support group. Engineers then investigate those incidents by moving across Databricks jobs, Spark logs, AWS services, internal documentation, historical incidents, and team communication channels.

For new projects, enhancements, defects, and long-term preventive actions, teams use **Jira** to track engineering work. This means a single production issue may start as a ServiceNow incident, require a technical investigation across Databricks and AWS, and become a Jira item if the issue requires a code change, infrastructure update, automation improvement, or platform enhancement.

## Hackathon Must-Have Requirements

OpsPilot AI must demonstrate that the agent behaves like a **digital engineer**, not just a chatbot. The system should solve real engineering problems by reasoning across multiple tools, orchestrating complex workflows, acting with meaningful autonomy, and keeping humans in control of approvals.

The hackathon implementation must clearly show that:

- **Codex solves real engineering problems** by inspecting technical evidence, generating proposed fixes, drafting runbook or code changes, and helping engineers move incidents toward resolution.
- **GPT reasons across multiple tools** by connecting ServiceNow incident context, Databricks execution details, AWS infrastructure signals, Jira delivery work, logs, documentation, historical incidents, and team communication.
- **The system orchestrates complex workflows** by chaining investigation, evidence collection, root cause analysis, action recommendation, approval, workflow execution, ticket updates, reporting, and knowledge-base learning.
- **There is meaningful autonomy** because OpsPilot AI can independently plan an investigation, decide what evidence to collect next, compare current and historical failures, recommend remediation, prepare updates, and execute only approved operational actions.
- **Human approval and governance are built in** so sensitive actions such as restarting jobs, scaling resources, triggering deployments, changing ticket states, or notifying stakeholders require explicit engineer approval.

At minimum, the automated system must provide these six capabilities:

1. **Reasoning across multiple systems**: understand and correlate signals from ServiceNow, Databricks, AWS, Jira, documentation, logs, and communication tools.
2. **Evidence gathering**: collect relevant incident details, logs, run history, cloud dependency checks, recent changes, prior incidents, and runbook guidance.
3. **Action recommendation**: produce evidence-backed root cause hypotheses, confidence scores, remediation plans, risks, and next-best actions.
4. **Approved workflow execution**: carry out approved tasks such as restarting jobs, running runbooks, scaling compute, creating tickets, or sending notifications.
5. **Outcome documentation**: generate ServiceNow work notes, Jira updates, stakeholder summaries, root cause analyses, impact assessments, and postmortem drafts.
6. **Learning from previous incidents**: index recurring failures, resolutions, operational patterns, and preventive actions so future investigations become faster and more accurate.

## Problem Statement

Enterprise operations teams waste significant time on repetitive investigation and coordination tasks. When a production workload fails, engineers must manually gather evidence from multiple disconnected systems before they can identify the probable root cause, communicate impact, and decide on remediation.

For example, when a Databricks production job fails, an engineer must often:

- Identify the failing pipeline, workflow, job, notebook, or cluster.
- Inspect Databricks cluster logs and Spark driver/executor logs.
- Review Spark errors, task failures, application traces, and workflow history.
- Verify AWS cloud storage permissions, S3 paths, IAM roles, secrets, networking, and connectivity.
- Compare the failed run with previous successful runs.
- Search internal documentation, SOPs, runbooks, wikis, and past incident reports.
- Review recent code changes, deployment activity, infrastructure changes, and related Jira work.
- Identify the probable root cause and confidence level.
- Notify stakeholders with a clear status update.
- Create or link a Jira ticket when the fix requires engineering work.
- Prepare post-incident documentation such as incident summaries, root cause analysis, impact assessment, and preventive actions.

This process often takes **30–90 minutes per incident** before an engineer can provide an actionable answer. The time is not spent only on technical troubleshooting; it is also spent switching tools, searching context, comparing historical evidence, documenting findings, coordinating with stakeholders, and translating technical failures into operational updates.

The core problem is that incident context, platform telemetry, cloud infrastructure signals, knowledge articles, historical incidents, delivery work, and communication artifacts are fragmented across many enterprise systems. Teams need an intelligent assistant that can act like a digital engineer: reason across tools, gather evidence, decide what to inspect next, recommend actions, execute approved workflows, document outcomes, and learn from previous incidents while keeping humans in control of sensitive operational actions.

## Proposed Solution

OpsPilot AI reduces repetitive incident investigation and coordination into a conversational workflow. Instead of manually gathering evidence, an engineer can ask a natural-language question such as:

> Why did today's Customer360 pipeline fail?

OpsPilot AI automatically:

1. Retrieves workflow execution history from Databricks.
2. Collects Spark, cluster, application, and workflow logs.
3. Searches internal runbooks, SOPs, wikis, and past incident reports.
4. Checks AWS cloud storage connectivity, permissions, credentials, and related infrastructure dependencies.
5. Reviews recent code, deployment, infrastructure, and Jira changes.
6. Correlates similar historical incidents and known recurring failures.
7. Identifies the probable root cause and assigns a confidence score.
8. Suggests a remediation plan with supporting evidence.
9. Generates a proposed fix or runbook action when possible.
10. Opens or updates a ServiceNow/Jira ticket and drafts a stakeholder status update after user approval.

The engineer receives an actionable, evidence-backed summary instead of manually gathering information from every system.

## Example Workflow

A user reports that the Customer360 Databricks pipeline failed and creates a ServiceNow incident assigned to the enterprise operations or data platform support group.

The engineer asks OpsPilot AI:

> Investigate the Customer360 incident and explain why today's Databricks pipeline failed.

OpsPilot AI performs the investigation, summarizes the likely root cause, recommends remediation, drafts the ServiceNow work note, proposes a Jira follow-up item if needed, and prepares a stakeholder update. The engineer reviews the evidence and approves any ticket updates, notifications, job restarts, infrastructure changes, or runbook executions.

## Agent Architecture and Orchestration Flow

OpsPilot AI should demonstrate an autonomous agent architecture where a user request is converted into a planned, multi-worker investigation and execution workflow. The expected flow is:

```text
User
  ↓
Planner Agent
  ↓
Task Graph
  ↓
Multiple Workers
  ├── GitHub Worker
  ├── Databricks Worker
  ├── AWS Worker
  ├── Jira Worker
  ├── Slack/Teams Worker
  ├── Knowledge Base Worker
  ├── Log Analyzer Worker
  └── Metrics Worker
  ↓
Reasoning Engine
  ↓
Execution Plan
  ↓
Approval
  ↓
Execute Actions
  ↓
Report
```

### Orchestration Responsibilities

- **User** submits a natural-language operational request, such as asking why a Databricks pipeline failed or requesting investigation of a ServiceNow incident.
- **Planner Agent** converts the request into an investigation strategy, identifies required systems, defines success criteria, and decides which workers are needed.
- **Task Graph** represents the investigation as ordered and parallelizable tasks with dependencies, inputs, expected outputs, and completion status.
- **Multiple Workers** gather specialized evidence from enterprise systems without forcing the engineer to manually switch tools.
- **Reasoning Engine** combines worker outputs, resolves conflicting evidence, compares current and historical patterns, identifies probable root cause, and assigns confidence scores.
- **Execution Plan** proposes remediation steps, communication updates, ticket changes, Jira follow-up items, runbook actions, and rollback considerations.
- **Approval** ensures a human engineer reviews evidence and authorizes sensitive actions before execution.
- **Execute Actions** performs only approved tasks, such as restarting a job, creating a Jira item, updating ServiceNow, notifying Slack/Teams, or triggering an approved runbook.
- **Report** documents the investigation, root cause, evidence, executed actions, open risks, follow-up work, and lessons learned.

### Worker Responsibilities

- **GitHub Worker** reviews recent commits, pull requests, configuration changes, deployment manifests, and code changes related to the failing workflow.
- **Databricks Worker** retrieves workflow runs, job parameters, notebook context, cluster events, Spark logs, task failures, and pipeline status.
- **AWS Worker** checks S3 paths, IAM permissions, secrets, network connectivity, compute availability, storage access, and recent infrastructure changes.
- **Jira Worker** finds related stories, defects, incidents, enhancements, releases, and long-term remediation tasks.
- **Slack/Teams Worker** drafts stakeholder updates and can notify channels after approval.
- **Knowledge Base Worker** searches runbooks, SOPs, wikis, internal documentation, known-error records, and previous incident reports.
- **Log Analyzer Worker** summarizes logs, extracts error signatures, identifies anomalies, and compares current failures with known patterns.
- **Metrics Worker** reviews operational metrics such as job duration, failure rate, cluster utilization, data volume, latency, cost, and service health indicators.

## Key Features

### AI Incident Investigation

- Perform multi-step root cause analysis across Databricks, AWS, ServiceNow, Jira, and internal knowledge sources.
- Summarize logs, Spark errors, cluster events, workflow failures, and application traces in plain language.
- Compare current failures with historical incidents and previous successful runs.
- Provide confidence scoring for probable root causes and recommendations.
- Separate evidence, assumptions, recommended actions, and required approvals.

### Enterprise Knowledge Agent

OpsPilot AI searches across enterprise knowledge sources using semantic retrieval and reasoning, including:

- Runbooks
- SOPs
- Internal documentation
- Wikis
- Past incident reports
- Known-error records
- Previous ServiceNow incidents
- Historical Jira defects, tasks, and enhancements

### Autonomous Workflow Execution

After engineer approval, OpsPilot AI can execute approved operational workflows such as:

- Restarting failed Databricks jobs.
- Scaling compute resources.
- Triggering deployment pipelines.
- Running approved operational runbooks.
- Creating or updating ServiceNow and Jira tickets.
- Notifying stakeholders in Slack or Microsoft Teams.

### Executive Reporting

OpsPilot AI automatically generates operational reporting artifacts such as:

- Incident summaries.
- Root cause analyses.
- Impact assessments.
- Daily operational reports.
- Suggested preventive actions.
- Postmortem drafts.

### Learning from Operations

OpsPilot AI builds and improves an enterprise operations knowledge base by indexing:

- Recurring failures.
- Resolutions and remediation steps.
- Operational patterns.
- Incident-to-Jira follow-up links.
- Preventive actions and long-term fixes.

This learning loop improves future investigations by making similar incidents easier to detect, explain, and resolve.

## Functional Requirements

### Incident Intake and Triage

- Read assigned ServiceNow incidents for the operations or data platform support group.
- Extract metadata such as short description, detailed description, caller, priority, impact, urgency, status, assignment group, comments, work notes, and attachments.
- Classify the issue type, such as Databricks job failure, AWS access issue, data quality issue, performance issue, deployment issue, user access issue, or enhancement request.
- Identify missing information and draft clarification questions for the user when required.

### Databricks Investigation

- Identify impacted Databricks workspaces, workflows, jobs, notebooks, clusters, and pipeline runs.
- Retrieve workflow execution history, job run details, run parameters, failed tasks, error messages, cluster events, and Spark logs.
- Compare failed runs with previous successful runs to identify data, code, dependency, configuration, or infrastructure differences.
- Summarize Databricks failures in a way that operations teams, data engineers, and stakeholders can understand.

### AWS Investigation

- Validate AWS dependencies such as S3 data paths, IAM roles, policies, secrets, networking, compute resources, and storage permissions.
- Detect access failures, missing files, expired credentials, permission changes, connectivity issues, throttling, or resource availability problems.
- Correlate AWS findings with Databricks job failures, ServiceNow incident details, and recent infrastructure changes.

### Knowledge and History Search

- Search runbooks, SOPs, internal documentation, wikis, knowledge articles, previous ServiceNow incidents, known-error records, and historical Jira items.
- Identify similar past incidents and summarize how they were resolved.
- Recommend whether the current issue is a one-time operational incident, recurring problem, defect, or enhancement opportunity.

### ServiceNow Workflow Support

- Draft ServiceNow work notes with investigation evidence, technical findings, and next steps.
- Draft user-facing incident updates in clear, non-technical language.
- Recommend incident priority changes, reassignment, or escalation when appropriate.
- Suggest closure notes after remediation is completed.
- Require engineer approval before posting updates, changing incident state, or notifying users.

### Jira Workflow Support

- Create or link Jira stories, defects, tasks, or enhancements when an incident requires longer-term engineering work.
- Generate Jira descriptions with problem summary, evidence, acceptance criteria, impact, recommended implementation steps, and linked ServiceNow incident references.
- Track recurring incident patterns that should become backlog items or platform improvements.

### Digital Engineer Workflow Orchestration

- Accept user requests and route them through a planner agent, task graph, specialized workers, reasoning engine, execution plan, approval gate, action executor, and final report.
- Create and update an investigation plan based on the incident, available evidence, and confidence level.
- Reason across ServiceNow, GitHub, Databricks, AWS, Jira, Slack/Teams, metrics, logs, documentation, historical incidents, and communication channels instead of treating each source independently.
- Build a task graph that supports parallel workers, dependency tracking, retries, status updates, and evidence handoff between workers.
- Decide the next best evidence to gather when the root cause is uncertain.
- Recommend safe remediation actions based on evidence, historical fixes, and approved runbooks.
- Generate proposed code, configuration, or runbook changes when applicable.
- Execute approved actions such as restarting jobs, scaling compute, triggering deployments, creating tickets, and sending notifications.
- Record every proposed action, approval, execution result, and rollback note for auditability.
- Demonstrate meaningful autonomy by progressing from incident intake to evidence collection, diagnosis, recommendation, approved execution, and outcome documentation with minimal manual coordination.

### Reporting and Post-Incident Documentation

- Generate incident summaries, root cause analyses, impact assessments, daily operational reports, and postmortem drafts.
- Suggest preventive actions based on recurring failure patterns.
- Link incident outcomes to Jira follow-up work and long-term platform improvements.

### Human Approval and Governance

- Keep engineers in control of sensitive actions such as updating tickets, notifying stakeholders, restarting jobs, scaling resources, triggering deployments, or applying fixes.
- Provide clear evidence, assumptions, confidence scores, and risk notes before recommending remediation.
- Maintain an audit trail of data gathered, actions proposed, approvals received, and actions executed.

## Target Users

- Site Reliability Engineers (SREs)
- DevOps Engineers
- Data Engineers
- Cloud Operations Teams
- Platform Engineers
- IT Operations
- Enterprise Support Teams
- Data science operations teams
- Databricks support engineers
- ServiceNow incident support groups
- Jira-based project and enhancement teams

## Core Value

OpsPilot AI reduces the time required to investigate and coordinate enterprise incidents by connecting ServiceNow, Jira, Databricks, AWS, logs, documentation, runbooks, historical incidents, and team communication channels into a single AI-assisted workflow. It acts like a digital engineer that can reason across multiple systems, gather evidence, recommend actions, execute approved workflows, document outcomes, and learn from previous incidents. It helps teams move from fragmented manual investigation to evidence-backed root cause analysis, approved remediation, stakeholder communication, post-incident reporting, and continuous operational learning.

## Implementation Needs

To implement OpsPilot AI as an agentic digital engineer, the project needs the following inputs, integrations, and engineering components.

### Access and Integrations

- **ServiceNow API access** to read assigned incidents, comments, work notes, attachments, priorities, assignment groups, and status history, and to post approved updates.
- **Databricks API access** to retrieve workflows, jobs, runs, notebooks, cluster events, Spark logs, task failures, job parameters, and execution history.
- **AWS access** with least-privilege permissions to inspect S3 paths, IAM role assumptions, policies, secrets references, networking, compute/resource health, and relevant CloudWatch logs or metrics.
- **Jira API access** to search issues, create defects/tasks/stories, link follow-up work to ServiceNow incidents, and read project/release context.
- **GitHub access** to inspect repositories, commits, pull requests, deployment manifests, configuration changes, and recent code changes related to failed workflows.
- **Slack or Microsoft Teams access** to draft and send approved stakeholder notifications.
- **Knowledge base access** for runbooks, SOPs, internal documentation, wikis, known-error records, and previous incident reports.
- **Metrics and logging access** for Databricks logs, CloudWatch metrics, application logs, pipeline metrics, and platform health signals.

### Data and Knowledge Requirements

- Sample ServiceNow incidents representing common Databricks, AWS, access, data quality, deployment, and performance issues.
- Historical incident and resolution data for similarity search and learning.
- Runbooks and SOPs that define approved operational actions.
- Example Jira defects, enhancements, and project tasks connected to incidents.
- Sample Databricks job run histories, Spark logs, cluster events, and failure traces.
- AWS dependency examples such as S3 locations, IAM roles, secrets, network paths, and service health indicators.
- A taxonomy of incident categories, severity levels, assignment rules, and escalation paths.

### Core Engineering Components

- **Planner Agent** to interpret the user request, determine the investigation strategy, and generate the task graph.
- **Task Graph Engine** to manage task dependencies, parallel worker execution, retries, status tracking, and evidence handoff.
- **Specialized Workers** for GitHub, Databricks, AWS, Jira, Slack/Teams, knowledge base search, log analysis, and metrics.
- **Reasoning Engine** to correlate evidence, compare historical incidents, produce root cause hypotheses, score confidence, and recommend next actions.
- **Approval Gate** to require human confirmation before sensitive actions such as restarting jobs, changing tickets, notifying stakeholders, scaling resources, or triggering deployments.
- **Execution Layer** to perform approved actions through enterprise APIs and record execution results.
- **Reporting Layer** to generate incident summaries, ServiceNow work notes, Jira descriptions, stakeholder updates, root cause analyses, impact assessments, and postmortem drafts.
- **Learning Layer** to index incidents, evidence, resolutions, recurring patterns, and preventive actions for future retrieval.

### Security and Governance Requirements

- Use least-privilege access for every integration.
- Store secrets in an approved secret manager and never expose credentials in prompts, logs, or reports.
- Log all tool calls, retrieved evidence, recommendations, approvals, and executed actions.
- Separate read-only investigation permissions from write/action permissions.
- Require human approval for production-impacting actions.
- Redact sensitive data from summaries and stakeholder updates.
- Support audit review of what the agent saw, reasoned, recommended, and executed.

### MVP Scope for Hackathon

For a hackathon demo, the first implementation should focus on a narrow but realistic incident workflow:

1. User asks why a specific Databricks pipeline failed.
2. Planner Agent creates a task graph.
3. Databricks Worker retrieves job history and Spark/log error details.
4. AWS Worker checks S3/IAM/storage connectivity assumptions.
5. Knowledge Base Worker searches runbooks and previous incidents.
6. Jira/GitHub Worker checks recent related changes.
7. Reasoning Engine produces probable root cause, confidence score, evidence, and remediation plan.
8. Approval Gate asks the engineer to approve ticket updates or operational actions.
9. Execution Layer drafts or posts an approved ServiceNow/Jira update.
10. Reporting Layer produces an incident summary and suggested preventive action.

### Decisions Needed Before Build

- Which systems will be real integrations for the demo and which will be mocked or simulated?
- Which Databricks pipeline or sample incident should be used as the primary demo scenario?
- What actions are safe for the agent to execute during the hackathon demo?
- Which approval workflow should be used: command-line approval, web UI approval, Slack/Teams approval, or ServiceNow approval?
- What knowledge base format will be used initially: markdown files, Confluence export, vector database, or static demo documents?
- What success metrics should be shown: investigation time saved, number of systems queried, confidence score, evidence count, or automated documentation quality?
