# scrumgenie
AI-powered Scrum Master toolkit for Jira automation, sprint and team insights, delivery and executive reporting 

## Overview

ScrumGenie helps Scrum Masters, Delivery Leads, and Agile teams reduce administrative overhead by turning everyday communication into structured delivery artifacts.

It is designed to help teams:

- generate Jira stories, tasks, and defects from chats and emails
- create concise Jira updates from standups and technical discussions
- produce sprint summaries and executive status reports
- support Agile delivery without overburdening developers

## Why ScrumGenie?

Engineering teams often drift away from updating Jira consistently because status updates, comments, and documentation feel like overhead.

ScrumGenie bridges that gap by using AI prompts and automation patterns to translate:

- Teams chats
- email threads
- standup notes
- incident discussions
- sprint updates

into:

- Jira work items
- Jira comments
- sprint health summaries
- retrospective insights
- executive reports

## Who This Is For?

ScrumGenie is built for:

- Scrum Masters
- Agile Delivery Leads
- Technical Project Managers
- Engineering Managers
- teams using hybrid Agile + executive reporting models

## Core Use Cases

### 1. Backlog Creation
Convert daily conversations into:

- user stories
- technical tasks
- defects
- technical debt items

### 2. Daily Jira Updates
Create Jira-ready comments that summarize:

- work completed
- work in progress
- blockers
- next steps

### 3. Sprint Planning Support
Use AI prompts to:

- recommend sprint scope
- identify missing acceptance criteria
- detect oversized stories
- highlight dependency risks

### 4. Executive Reporting
Generate leadership-friendly summaries that include:

- completed work
- in-progress work
- delivery risks
- upcoming milestones

## Repository Structure

```text
scrumgenie/
├── README.md
├── prompts/
│   ├── backlog-creation/
│   ├── jira-updates/
│   ├── sprint-management/
│   └── executive-reporting/
│   
├── templates/
│   ├── jira-story-template.md
│   ├── jira-defect-template.md
│   ├── jira-comment-template.md
│   ├── sprint-summary-template.md
│   └── executive-status-template.md
├── examples/
│   ├── teams-chat-to-story.md
│   ├── email-to-defect.md
│   ├── standup-to-jira-comment.md
│   └── weekly-status-report-example.md
└── docs/
    ├── use-cases.md
    ├── workflow.md
    └── prompt-engineering-guide.md

Add initial README for ScrumGenie
