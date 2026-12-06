# devorbit-public
It's a Public showcase of **DevOrbit** - an AI-powered engineering workflow orchestrator that integrates Jira, GitLab, SonarQube, and Confluence to automate and streamline the software development lifecycle through intelligent multi-agent workflows.

🔒 Curious to explore the actual code? The main repository is private and requires approval for access. Drop by, request access, and once approved, you're in! 🚀

## 🚀 Meet DevOrbit
I built DevOrbit, an AI-native command center for developers. Ask in plain English; a Supervisor routes the work to specialist agents across Jira, GitLab, SonarQube, Confluence and my local code. It plans from real tickets and code, implements and tests in isolated worktrees, reviews its own changes, and asks for my approval before every write. It also schedules automations from chat, and tracks cost, latency and reliability for every run. 
Stack: Python, FastAPI, LangGraph, Anthropic API, PostgreSQL, Redis, Celery, Docker, Next.js, React, TypeScript, Jira, GitLab, SonarQube, Confluence APIs.

👇 Swipe through to see how it works.

# 1. Login and the idea
DevOrbit, an AI-native command center for developers. One conversation replaces the daily switching between Jira, GitLab, SonarQube, Confluence and the terminal. It's multi-user: each developer connects their own accounts and everything runs as them.

![DevOrbit Login](assets/Loginpage-01.png)

![DevOrbit Login](assets/landingPage-02.png)

# 2. Dashboard overview
**Screenshot 1: Results and Health**

- **Six Headline Numbers:** For the last 7 days: 87 successful executions, 4 failed, 98 in total, 1 merge request created, 1 Jira ticket updated, and 21 files changed. Each card compares with the previous period.

- **Execution Trend:** Successes and failures per day, switchable between daily, weekly, and monthly views. You can see the busy days at a glance.

- **Task Outcomes:** A 96% success rate (87 succeeded, 4 failed), plus the runs still in progress and the ones cancelled.

- **Recent Executions:** Every request in plain English, with its Jira ticket, the engine that ran it (LangGraph), how long it took, and whether it succeeded. For example: *"Can you implement maps-3892 on oml?"* finished in 1m 35s.

- **Integration Health:** Jira, GitLab, SonarQube, and Confluence, each showing connection status, when it was last checked, and which account it uses.

![DevOrbit Login](assets/Dashboard-03.png)

**Screenshot 2: The Agents and the Audit Trail**

- **Agent Activity:** Displays all nine specialist agents coordinated by the Supervisor: Supervisor, Jira, Code Understanding, Development, Testing & Review, Integration & Quality, Git & Delivery, Knowledge, and Scheduler. Each agent shows its latest status, last execution time, duration, and successful or failed run counts. For example, the Supervisor successfully routed 183 requests, with 4 failures.

- **Recent Activity:** Provides a timestamped audit trail of actions performed on your behalf, including *Implemented MAPS-3892 in OML*, *Logged 4h on MAPS-3815*, *Opened !56 in OML*, *Committed feature/MAPS-3891…*, and *Moved MAPS-3815 to Delivered*. Every action is recorded with its timestamp, providing visibility into what happened and when.
  
![DevOrbit Login](assets/Dashboard-04.png)

# 3. Integrations
Bring your own tokens. Jira, GitLab, SonarQube and Confluence connect with each user's own personal access token. Tokens are stored encrypted, and nothing is shared between users. Repositories map to Jira projects, GitLab projects and test commands.
![DevOrbit Login](assets/Integration-menu-05.png)

# 4. DevOrbit Chat - From natural-language requests to autonomous engineering workflows.
The Chat interface is the central interaction hub of DevOrbit, where developers can manage their engineering workflows through natural-language conversations instead of switching between multiple tools.
![DevOrbit Login](assets/Chat-menu-06.png)

# 5 Plain English to live Jira data
Plain English in, live data out. The Supervisor turned this into a Jira query and the Jira agent ran it. The timeline shows which agent ran each step and how long it took. Read-only requests like this need no approval.

Here, the Jira agent processes the request to fetch high-priority tickets.
![DevOrbit Login](assets/first-Chat-07.png)

- Live Execution Tracking: Monitor the workflow in real time, including agent activity, execution status, and processing duration.
- Approval-Free Read Operations: Read-only requests, such as fetching Jira tickets, execute without requiring manual approval.
![DevOrbit Login](assets/first-Chat-08.png)

# 6. Ticket plus code: the AI-native moment

- **Understand:** Click the **Understand** button to get an AI-powered explanation of the selected Jira ticket, helping developers quickly understand its requirements, context and implementation details directly within DevOrbit. Certain ticket descriptions and confidential information have been intentionally blurred to protect business data.
- Here DevOrbit reads the Jira ticket, then Claude Code explores the actual repository and drafts an implementation plan that names the real files to change.
![DevOrbit Login](assets/first-Chat-09.png)

# 7. Answers across tools
One question, three systems. The answer combines git history, Jira and GitLab: the commit, the ticket and the merge request, including the branch it targeted. This usually takes a developer many minutes by hand.
![DevOrbit Login](assets/first-Chat-10.png)

🔒 **Confidentiality Notice:** Detailed Git history, commit information, ticket descriptions, merge request contents, and implementation logs have been intentionally blurred to protect confidential project and business information. Key section headings and workflow highlights remain visible for demonstration purposes.

# 8. Human approval on every write
DevOrbit generates Jira comments based on natural-language instructions and presents them for review before publishing. Users can refine the proposed comment through additional prompts, modify the assignee, and use Revise Comment to update the draft. Once satisfied, they can click Approve to publish it to Jira. Sensitive implementation details and merge request links are blurred in this screenshot for confidentiality.
![DevOrbit Login](assets/first-Chat-11.png)

- **Merge Verification & Jira Updates:** DevOrbit verifies successful GitLab merges into the develop branch, checks pipeline status, and prepares the corresponding Jira updates. Once verified, it can post the update to the linked Jira ticket, keeping development and delivery activities synchronized.
![DevOrbit Login](assets/first-Chat-12.png)

# 9. Code Review, Testing & Controlled Delivery

**Implement, validate, review, and deliver — all from one place.**

DevOrbit provides an end-to-end development workflow where developers can:

- **Review Changes:** Inspect actual Git diffs, modified files, execution logs, and findings from the Testing & Review Agent through the Review Workspace.
- **Test & Validate:** Run tests, identify failures, perform bounded debugging, and review code quality findings, including SonarQube quality checks where configured.
- **Controlled Git Operations:** Approve or reject changes, commit selected files with an editable commit message, and push branches.
- **Merge Request Creation:** Create merge requests with configurable target branches, assignees, reviewers, and labels.
- **Integrated Workspace:** Access GitLab merge requests and pipeline logs, Jira tickets, Confluence knowledge search, and SonarQube quality information.

**Developer control remains central:** No changes are committed or pushed without the required approval, and DevOrbit never automatically merges a merge request. Developers can also commit changes made directly in their own IDE through the Local Workspace.

![DevOrbit Login](assets/first-Chat-13.png)

# 10. Chat-based scheduling and automation

**Automate your development workflow through conversation.** Schedule developer tasks directly from chat using natural language, whether for immediate execution, a specific future date and time, recurring schedules, or conditional triggers. This goes beyond worklog entries—you can schedule Jira comments and ticket updates, worklogs, Git commits, pushes, merge request creation, and other supported Jira, GitLab, and Confluence operations. Approve the scheduled action once, and DevOrbit executes it automatically at the configured time using Celery Beat, with execution results and notifications. All scheduled tasks are centrally listed in the **Schedules** menu, where you can view, pause, reschedule, or cancel them.

![DevOrbit Login](assets/Scheduler-14.png)

![DevOrbit Login](assets/Scheduler-15.png)

# 11. Execution traces and monitoring

**Complete visibility into every execution.** Track all DevOrbit workflows from a centralized execution history. Filter executions by Jira key, agent, status (Success, Failed, Running, Awaiting Approval, or Cancelled), and date range. Search specific requests and view execution IDs, associated tickets, repositories, active or last agent, execution duration, and timestamps. Each execution provides traceability into the multi-agent workflow, making it easy to monitor progress, investigate failures, and understand exactly what happened at every stage without anything running in a black box.

![DevOrbit Login](assets/Execution-16.png)

# 14. Execution Metrics, Cost & Reliability

**Complete visibility into AI performance, cost, and operational efficiency.** DevOrbit provides a centralized analytics dashboard to monitor the entire multi-agent execution lifecycle.

- **Execution Performance:** Track task completion rate, successful implementation rate, test pass rate, first-time test success, and tool-call failure rate.
- **Claude API Cost & Token Analytics:** Monitor estimated Claude API costs, daily spending trends, average cost per execution, input/output token consumption, and cached tokens. View cost breakdowns by agent, execution, and purpose to identify where resources are being consumed.
- **Agent-wise Latency:** Measure average, P50, P95, and maximum execution time across individual agents to identify performance bottlenecks.
- **Tool Calls & Retries:** Monitor total tool calls, failed calls, retried steps, and additional attempts to evaluate reliability.
- **Implementation Funnel:** Track code changes, tests passed, developer approvals, merge requests opened, and verified merges, along with completion rates across different request types.
- **Failure Analysis:** Identify recurring execution failures, group similar errors, and understand the reasons behind unsuccessful workflows.

**Purpose:** To make AI development measurable through token economics, Claude API cost estimation, agent performance, execution reliability, and end-to-end delivery metrics.
![DevOrbit Login](assets/Execution-metric-17.png)
![DevOrbit Login](assets/Execution-metric-18.png)


### Agent architecture and responsibilities
DevOrbit uses a modular, multi-agent architecture where each agent has a clearly defined responsibility, dedicated toolset, and permission level. The Supervisor Agent coordinates workflows and delegates tasks to specialized agents for Jira operations, code understanding, development, testing and review, Git delivery, integrations, knowledge management, and scheduling.

Each agent operates with controlled permissions (Read-only or Controlled), ensuring secure execution, approval-based modifications, and clear separation of responsibilities across the development lifecycle.
![DevOrbit Login](assets/Agents.png)






