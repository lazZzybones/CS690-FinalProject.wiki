# User Documentation

**Version:** 1.0.0

---

## Overview

Freelance Management System helps you organize projects and track deadlines in a simple console interface.

---

## Getting Started

When you start the application, you'll see:

```
╔═══════════════════════════════════════════════════════════════════════════╗
║                                                                           ║
║        FREELANCE MANAGEMENT SYSTEM v1.0.0                                ║
║        Organize your projects, deadlines, and clients                    ║
║                                                                           ║
╚═══════════════════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────┐
│           MAIN MENU                     │
├─────────────────────────────────────────┤
│ 1. Create New Project                   │
│ 2. View All Projects                    │
│ 3. Add Deadline to Project              │
│ 4. Exit                                 │
└─────────────────────────────────────────┘

Select an option: _
```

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
Select an option: 1

┌─────────────────────────────────────────┐
│      CREATE NEW PROJECT                 │
└─────────────────────────────────────────┘

Project Name: Website Redesign
Client Name: Acme Corp
Description: Update company website with new branding

✓ Project created successfully!

╔══════════════════════════════════════════════════════════════════
║ PROJECT DETAILS
╠══════════════════════════════════════════════════════════════════
║ ID:          a1b2c3d4-e5f6-7g8h-9i0j-k1l2m3n4o5p6
║ Name:        Website Redesign
║ Client:      Acme Corp
║ Description: Update company website with new branding
║ Status:      In Progress
║ Created:     2026-03-20 14:30
║ Deadline:    Not set
╚══════════════════════════════════════════════════════════════════

Press any key to continue...
```

The project is saved automatically to `projects.json`.

---

### 2. View All Projects (FR2)

See all your projects.

**Steps:**
1. Select option `2` from main menu
2. View the list

**Example with no projects:**

```
Select an option: 2

⚠ No projects found. Create your first project!

Press any key to continue...
```

**Example with projects:**

```
Select an option: 2

╔══════════════════════════════════════════════════════════════════
║ ALL PROJECTS (3 total)
╠══════════════════════════════════════════════════════════════════
║ 1. [a1b2c3d4] Website Redesign | Client: Acme Corp | Status: In Progress | Deadline: 2026-04-15
║ 2. [e5f6g7h8] Mobile App | Client: TechStart | Status: In Progress | No deadline
║ 3. [i9j0k1l2] Logo Design | Client: Brand Co | Status: In Progress | Deadline: 2026-03-25
╚══════════════════════════════════════════════════════════════════

Press Enter to view details of a project (or any other key to return): _
```

**Viewing project details:**

```
Press Enter to view details of a project (or any other key to return): [Enter]
Enter project number: 1

╔══════════════════════════════════════════════════════════════════
║ PROJECT DETAILS
╠══════════════════════════════════════════════════════════════════
║ ID:          a1b2c3d4-e5f6-7g8h-9i0j-k1l2m3n4o5p6
║ Name:        Website Redesign
║ Client:      Acme Corp
║ Description: Update company website with new branding
║ Status:      In Progress
║ Created:     2026-03-20 14:30
║ Deadline:    2026-04-15 - Final delivery to client
╚══════════════════════════════════════════════════════════════════

Press any key to continue...
```

---

### 3. Add Deadline to Project (FR3)

Set a deadline for a project.

**Steps:**
1. Select option `3` from main menu
2. Choose project number from the list
3. Enter deadline date as `yyyy-MM-dd`
4. Enter deadline description

**Example:**

```
Select an option: 3

┌─────────────────────────────────────────┐
│      ADD DEADLINE TO PROJECT            │
└─────────────────────────────────────────┘

╔══════════════════════════════════════════════════════════════════
║ ALL PROJECTS (2 total)
╠══════════════════════════════════════════════════════════════════
║ 1. [a1b2c3d4] Website Redesign | Client: Acme Corp | Status: In Progress | No deadline
║ 2. [e5f6g7h8] Mobile App | Client: TechStart | Status: In Progress | No deadline
╚══════════════════════════════════════════════════════════════════

Select project number: 1
Deadline date (yyyy-MM-dd): 2026-04-15
Deadline description: Final delivery to client

✓ Deadline added to project 'Website Redesign'
  Due: 2026-04-15 - Final delivery to client

Press any key to continue...
```

**Error example (invalid date):**

```
Select project number: 1
Deadline date (yyyy-MM-dd): 2026/04/15

⚠ Invalid date format. Please use yyyy-MM-dd.

Press any key to continue...
```

**Error example (past date):**

```
Select project number: 1
Deadline date (yyyy-MM-dd): 2026-01-15

❌ Error: Deadline date cannot be in the past.

Press any key to continue...
```

---

### 4. Exit Application

**Example:**

```
Select an option: 4

╔═══════════════════════════════════════════════════════════════════════════╗
║  Thank you for using Freelance Management System!                        ║
║  Your data has been saved.                                                ║
╚═══════════════════════════════════════════════════════════════════════════╝
```

All your data is automatically saved to `projects.json`.

---

## Data Storage

When you create or update projects, data is saved automatically to `projects.json`:

```json
[
  {
    "Id": "a1b2c3d4-e5f6-7g8h-9i0j-k1l2m3n4o5p6",
    "Name": "Website Redesign",
    "ClientName": "Acme Corp",
    "Description": "Update company website with new branding",
    "Status": "In Progress",
    "CreatedDate": "2026-03-20T14:30:00",
    "Deadline": {
      "Id": "q7r8s9t0-u1v2-w3x4-y5z6-a7b8c9d0e1f2",
      "ProjectId": "a1b2c3d4-e5f6-7g8h-9i0j-k1l2m3n4o5p6",
      "DueDate": "2026-04-15T00:00:00",
      "Description": "Final delivery to client",
      "IsCompleted": false
    }
  }
]
```

**Location:** Same folder as the application

**Restart:** When you restart the app, your projects are loaded automatically

---

## Common Workflows

### Starting a New Project

```
1. Launch application
2. Select option 1 (Create New Project)
3. Enter: "E-commerce Website"
4. Client: "Online Shop Inc"
5. Description: "Build shopping cart and payment integration"
6. Project saved!
7. Select option 3 (Add Deadline)
8. Choose project #1
9. Date: 2026-05-01
10. Description: "Launch date"
11. Done!
```

### Checking Your Deadlines

```
1. Launch application
2. Select option 2 (View All Projects)
3. See all projects with their deadlines
4. Press Enter to view details if needed
```

### Daily Review

```
1. Open app each morning
2. View all projects (option 2)
3. Check upcoming deadlines
4. Plan your day accordingly
```

---

## Tips

- **Clear names:** Use descriptive project names like "Website Redesign for Acme" instead of "Project1"
- **Set deadlines early:** Add deadlines when creating projects
- **Regular reviews:** Check option 2 daily to stay on track
- **Client info:** Always include client name for easy reference

---

## Troubleshooting

### "No projects found"

This appears when you haven't created any projects yet.

**Solution:** Select option 1 to create your first project.

---

### "Invalid date format"

You entered the date in wrong format.

**Wrong:** `04/15/2026`, `15-04-2026`, `April 15`

**Correct:** `2026-04-15`

**Format:** `YYYY-MM-DD` (Year-Month-Day)

---

### "Deadline cannot be in the past"

You tried to set a deadline for a date that already passed.

**Solution:** Choose today's date or a future date.

**Example:**
- Today is March 20, 2026
- ❌ `2026-03-15` (past)
- ✅ `2026-03-20` (today)
- ✅ `2026-04-15` (future)

---

### "Invalid project number"

You entered a number that doesn't exist in the list.

**Example:**
```
║ 1. Website Redesign
║ 2. Mobile App

Select project number: 5  ← Invalid! Only 1-2 exist
```

**Solution:** Enter a number from the displayed list (1 or 2 in this example).

---

### Data not loading

If your projects don't appear after restart:

1. Check if `projects.json` exists in the application folder
2. Make sure the file is not corrupted (should contain valid JSON)
3. Don't edit `projects.json` manually - use the application

---

## Next Steps

After mastering these features, look forward to v2.0.0 which will add:
- Client management
- Invoice tracking
- Project status updates
- Enhanced reporting
