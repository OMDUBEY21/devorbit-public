# devorbit-public
It's a Public showcase of **DevOrbit** - an AI-powered engineering workflow orchestrator that integrates Jira, GitLab, SonarQube, and Confluence to automate and streamline the software development lifecycle through intelligent multi-agent workflows.

🔒 Curious to explore the actual code? The main repository is private and requires approval for access. Drop by, request access, and once approved, you're in! 🚀

## 🚀 Meet DevOrbit
I built DevOrbit, an AI-native command center for developers. Ask in plain English; a Supervisor routes the work to specialist agents across Jira, GitLab, SonarQube, Confluence and my local code. It plans from real tickets and code, implements and tests in isolated worktrees, reviews its own changes, and asks for my approval before every write. It also schedules automations from chat, and tracks cost, latency and reliability for every run. 
Stack: Python, FastAPI, LangGraph, Anthropic API, PostgreSQL, Redis, Celery, Docker, Next.js, React, TypeScript, Jira, GitLab, SonarQube, Confluence APIs.

👇 Swipe through to see how it works.

# 1. Login and the idea
DevOrbit, an AI-native command center for developers. One conversation replaces the daily switching between Jira, GitLab, SonarQube, Confluence and the terminal. It's multi-user: each developer connects their own accounts and everything runs as them.

<img width="1916" height="1072" alt="Screenshot 2026-12-06 144752" src="https://github.com/user-attachments/assets/50961a7e-7b50-42bb-9167-8f9eed22a67b" />

<img width="1908" height="1079" alt="02 dev" src="https://github.com/user-attachments/assets/3a22e973-788d-40df-923d-d963456161e0" />


# 2. Dashboard overview
**Screenshot 1: Results and Health**

- **Six Headline Numbers:** For the last 7 days: 87 successful executions, 4 failed, 98 in total, 1 merge request created, 1 Jira ticket updated, and 21 files changed. Each card compares with the previous period.

- **Execution Trend:** Successes and failures per day, switchable between daily, weekly, and monthly views. You can see the busy days at a glance.

- **Task Outcomes:** A 96% success rate (87 succeeded, 4 failed), plus the runs still in progress and the ones cancelled.

- **Recent Executions:** Every request in plain English, with its Jira ticket, the engine that ran it (LangGraph), how long it took, and whether it succeeded. For example: *"Can you implement maps-3892 on oml?"* finished in 1m 35s.

- **Integration Health:** Jira, GitLab, SonarQube, and Confluence, each showing connection status, when it was last checked, and which account it uses.

<img width="1915" height="1072" alt="image" src="https://github.com/user-attachments/assets/590ab924-b8d4-4f74-b690-56abfaca2ba3" />




