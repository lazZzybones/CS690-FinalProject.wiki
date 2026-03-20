# User Documentation

**Version:** 1.0.0

---

## Overview

Freelance Management System helps you organize projects and track deadlines in a simple console interface.

---

## Features

### 1. Create New Project (FR1)

Add a new project to your system.

**Steps:**
1. Select option `1` from main menu
2. Enter project name (required)
3. Enter client name (required)
4. Enter description (optional)

**Example:**
```
Project Name: Website Redesign
Client Name: Acme Corp
Description: Update company website
```

The project is saved automatically.

---

### 2. View All Projects (FR2)

See all your projects.

**Steps:**
1. Select option `2` from main menu
2. View the list

**What you see:**
- Project ID (short version)
- Project name
- Client name
- Current status
- Deadline (if set)

**Optional:** Press Enter to view detailed info for any project.

---

### 3. Add Deadline to Project (FR3)

Set a deadline for a project.

**Steps:**
1. Select option `3` from main menu
2. Choose project number
3. Enter deadline date as `yyyy-MM-dd` (example: `2026-04-15`)
4. Enter deadline description

**Note:** Date must be today or in the future.

---

## Data Storage

Your projects are saved automatically to `projects.json` in the application folder. When you restart the app, your data is loaded automatically.

---

## Tips

- Use clear project names
- Set deadlines when you create projects
- Review your projects regularly with option 2

---

## Troubleshooting

**"No projects found"**
- Create your first project with option 1

**"Invalid date format"**
- Use format: `yyyy-MM-dd` (example: `2026-04-15`)

**"Deadline cannot be in the past"**
- Choose today's date or a future date
