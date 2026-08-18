Build a complete frontend-only cybersecurity SaaS dashboard called SentinelOps.

The application is a security monitoring platform.

Do NOT build a backend.

All data must come from realistic local mock data.

Application Structure

Create:

Main Navigation

Sidebar:

Overview
Security Events
Threat Detection
Assets
Vulnerabilities
Reports
Integrations
Settings

Bottom:

User profile
Organization
Collapse sidebar

Top navigation:

Search
Notifications
Help
Theme toggle
User menu

Responsive mobile sidebar required.

Dashboard Overview

Create a professional security operations dashboard.

Top statistics:

Security Score
Threats Detected
Threats Blocked
Vulnerabilities
Protected Assets

Create trend indicators:

percentage change
up/down indicator
comparison to previous period
Threat Activity

Create a large chart showing security events over time.

Filters:

24 Hours
7 Days
30 Days
90 Days

Create frontend-only interactive filtering.

Threat Distribution

Create visualization for:

Critical
High
Medium
Low

Use charts where appropriate.

Recent Security Events

Create a realistic table.

Columns:

Severity
Event
Source
Asset
Status
Time

Rows should be clickable.

Create status badges.

Event Detail

When an event is clicked, show a detail panel/modal.

Include:

Event ID
Severity
Source IP
Target
Detection rule
Timestamp
Description
Recommended action
Related events

Include buttons:

Mark Resolved
Ignore
Investigate

These interactions only need frontend state.

Vulnerabilities

Create a vulnerability management page.

Filters:

Severity
Status
Asset
Search

Table:

CVE
Severity
Asset
Description
Status
Discovered
Action

Clicking a vulnerability opens a detail view.

Assets

Create an asset inventory.

Types:

Server
Cloud
Database
Application
Endpoint

Show:

Asset name
Type
Environment
Risk score
Status
Last scan
Reports

Create a reports page.

Cards:

Weekly Security Report
Vulnerability Report
Threat Intelligence Report
Compliance Report

Include:

Generate Report
Download
View

Buttons may be simulated.

Settings

Create settings pages for:

Organization
Notifications
Security
Integrations
Appearance

Create functional frontend controls.

Search

Implement global frontend search.

Search:

events
vulnerabilities
assets

Use local data.

Design

The interface should resemble a premium enterprise security platform.

Dark-first.

Visual style:

professional
technical
dense but readable
minimal
sophisticated

Avoid making it look like a gaming dashboard.

Use subtle cyan/blue accent colors.

Charts should be clean and readable.

Responsive

Desktop:

Sidebar + main content.

Tablet:

Collapsed sidebar.

Mobile:

Drawer navigation.

Tables should become:

horizontally scrollable where appropriate
or responsive cards where better

Never allow the entire page to overflow horizontally.

Technical

Use:

React
TypeScript
Tailwind
Lucide icons
local mock data

Create reusable:

DataTable
StatCard
ChartCard
SeverityBadge
StatusBadge
Modal
Drawer
FilterBar
Search
Sidebar
Header

Avoid duplicated code.

Final Requirement

Do not create only static screenshots.

Interactions should work:

sidebar
filters
search
tabs
modals
drawers
settings
theme
status changes

No backend.

No API.

No authentication.

Build the complete application.

After implementation, inspect the UI and fix visual inconsistencies.