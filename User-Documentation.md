# User Documentation - v2.0.0

**Freelance Management System**

---

## Overview

Freelance Management System helps you organize projects, clients, invoices, and deadlines in a simple console interface.

---

## Getting Started

When you start the application:

```bash
cd FreelanceManagementSystem
dotnet run
```

You'll see:

```
╔═══════════════════════════════════════════════════════════════════════════╗
║        FREELANCE MANAGEMENT SYSTEM v2.0.0                                ║
║        Organize projects, clients, invoices, and deadlines               ║
╚═══════════════════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────┐
│           MAIN MENU                     │
├─────────────────────────────────────────┤
│ PROJECTS                                │
│ 1. Create New Project                   │
│ 2. View All Projects                    │
│ 3. Add Deadline to Project              │
│ 4. View Upcoming Deadlines              │
│ 9. Update Project Status                │
├─────────────────────────────────────────┤
│ CLIENTS                                 │
│ 5. Add New Client                       │
│ 6. View All Clients                     │
├─────────────────────────────────────────┤
│ INVOICES                                │
│ 7. Create Invoice                       │
│ 8. View Invoice Status                  │
├─────────────────────────────────────────┤
│ 0. Exit                                 │
└─────────────────────────────────────────┘
```

---

## Features

### 1. Create New Project (FR1)

Add a new project to your system.

**Steps:**
1. Select option `1` from main menu
2. Choose client from list (or add client first with option 5)
3. Enter project name
4. Enter description (optional)

**Example:**
```
Available Clients:
1. John Doe (Acme Corp)
2. Jane Smith (Tech Co)

Select client number: 1
Project Name: Website Redesign
Description: Update company website with new branding

✓ Project created successfully!
```

---

### 2. View All Projects (FR2)

See all your projects.

**Steps:**
1. Select option `2` from main menu
2. View the list

**Example:**
```
╔══════════════════════════════════════════════════════════════════
║ ALL PROJECTS (3 total)
╠══════════════════════════════════════════════════════════════════
║ 1. [a1b2c3d4] Website Redesign | Client: John Doe | Status: In Progress
║ 2. [e5f6g7h8] Mobile App | Client: Jane Smith | Status: In Progress
║ 3. [i9j0k1l2] Logo Design | Client: John Doe | Status: Completed
╚══════════════════════════════════════════════════════════════════
```

---

### 3. Add Deadline to Project (FR3)

Set a deadline for a project.

**Steps:**
1. Select option `3` from main menu
2. Choose project number
3. Enter deadline date as `yyyy-MM-dd` (e.g., `2026-04-15`)
4. Enter deadline description

**Example:**
```
1. Website Redesign
2. Mobile App

Select project number: 1
Deadline date (yyyy-MM-dd): 2026-04-15
Deadline description: Final delivery to client

✓ Deadline added to project 'Website Redesign'
  Due: 2026-04-15 - Final delivery to client
```

**Note:** Date must be today or in the future.

---

### 4. View Upcoming Deadlines (FR4) - NEW in v2.0.0

See all deadlines sorted by date with status indicators.

**Steps:**
1. Select option `4` from main menu
2. View all deadlines

**Example:**
```
╔══════════════════════════════════════════════════════════════════
║ UPCOMING DEADLINES (3 total)
╠══════════════════════════════════════════════════════════════════
║ 2026-04-10 | Website Redesign | Final delivery [3 days left]
║ 2026-04-15 | Mobile App | Beta release [8 days left]
║ 2026-04-05 | Logo Design | Client presentation [OVERDUE by 1 day]
╚══════════════════════════════════════════════════════════════════
```

**Features:**
- Sorted by due date (earliest first)
- Overdue deadlines shown in **red**
- Days remaining/overdue displayed
- Shows project name and deadline description

---

### 5. Add New Client (FR7) - NEW in v2.0.0

Add clients to your database.

**Steps:**
1. Select option `5` from main menu
2. Enter client name (required)
3. Enter email (required)
4. Enter phone
5. Enter company

**Example:**
```
Client Name: John Doe
Email: john@example.com
Phone: 123-456-7890
Company: Acme Corp

✓ Client added successfully!

╔══════════════════════════════════════════════════════════════════
║ CLIENT DETAILS
╠══════════════════════════════════════════════════════════════════
║ ID:       a1b2c3d4-e5f6-7g8h-9i0j-k1l2m3n4o5p6
║ Name:     John Doe
║ Company:  Acme Corp
║ Email:    john@example.com
║ Phone:    123-456-7890
║ Added:    2026-04-06
╚══════════════════════════════════════════════════════════════════
```

---

### 6. View All Clients (FR8) - NEW in v2.0.0

View your client database.

**Steps:**
1. Select option `6` from main menu
2. View all clients

**Example:**
```
╔══════════════════════════════════════════════════════════════════
║ ALL CLIENTS (3 total)
╠══════════════════════════════════════════════════════════════════
║ 1. [a1b2c3d4] John Doe | Acme Corp | john@example.com | 123-456-7890
║ 2. [e5f6g7h8] Jane Smith | Tech Co | jane@tech.com | 987-654-3210
║ 3. [i9j0k1l2] Bob Wilson | Design Inc | bob@design.com | 555-1234
╚══════════════════════════════════════════════════════════════════
```

---

### 7. Create Invoice (FR5) - NEW in v2.0.0

Generate invoices for your projects.

**Steps:**
1. Select option `7` from main menu
2. Choose project number
3. Enter invoice amount
4. Enter due date

**Example:**
```
1. Website Redesign
2. Mobile App

Select project number: 1
Invoice amount: $1500
Due date (yyyy-MM-dd): 2026-05-01

✓ Invoice created successfully!

╔══════════════════════════════════════════════════════════════════
║ INVOICE DETAILS
╠══════════════════════════════════════════════════════════════════
║ Invoice #:  INV-202604-0001
║ Amount:     $1500.00
║ Issue Date: 2026-04-06
║ Due Date:   2026-05-01
║ Status:     UNPAID
║ Project ID: a1b2c3d4...
║ Client ID:  e5f6g7h8...
╚══════════════════════════════════════════════════════════════════
```

**Features:**
- Auto-generated invoice numbers (format: INV-YYYYMM-XXXX)
- Automatic issue date (today)
- Due date validation (must be today or future)
- Amount validation (must be > 0)

---

### 8. View Invoice Status (FR6) - NEW in v2.0.0

Track all invoices and their payment status.

**Steps:**
1. Select option `8` from main menu
2. View all invoices with status

**Example:**
```
╔══════════════════════════════════════════════════════════════════
║ ALL INVOICES (4 total)
╠══════════════════════════════════════════════════════════════════
║ 1. [INV-202604-0001] $1500.00 | Due: 2026-05-01 | UNPAID
║ 2. [INV-202604-0002] $2000.00 | Due: 2026-04-15 | UNPAID
║ 3. [INV-202603-0001] $1000.00 | Due: 2026-04-01 | PAID
║ 4. [INV-202603-0002] $500.00  | Due: 2026-03-15 | OVERDUE (22 days)
╠══════════════════════════════════════════════════════════════════
║ PAID: $1000.00 | UNPAID: $4000.00
╚══════════════════════════════════════════════════════════════════
```

**Status Colors:**
- **Green** - PAID
- **Yellow** - UNPAID (not overdue)
- **Red** - OVERDUE

**Financial Summary:**
- Total paid invoices
- Total unpaid invoices
- Outstanding amount

---

### 9. Update Project Status (FR9) - NEW in v2.0.0

Change the status of your projects.

**Steps:**
1. Select option `9` from main menu
2. Choose project number
3. Select new status

**Example:**
```
1. Website Redesign (Current: In Progress)
2. Mobile App (Current: In Progress)

Select project number: 1

Available statuses:
1. In Progress
2. Completed
3. On Hold
4. Cancelled

Select new status: 2

✓ Project status updated to: Completed
```

**Available Statuses:**
- **In Progress** - Active work
- **Completed** - Finished
- **On Hold** - Paused
- **Cancelled** - Terminated

---

## Data Storage

All data is saved automatically in JSON files:

- **projects.json** - Project data
- **clients.json** - Client database
- **invoices.json** - Invoice records

**Location:** Same folder as the application

**Automatic:** Data loads when you start, saves when you exit or make changes

**Backup:** Copy these JSON files to backup your data

---

## Common Workflows

### Starting a New Project Workflow

1. Launch application
2. **Add client first** (if new): Option 5
3. **Create project**: Option 1, select client
4. **Add deadline**: Option 3
5. **Create invoice** when ready: Option 7
6. **Update status** as you work: Option 9

### Weekly Review Workflow

1. **View upcoming deadlines**: Option 4
2. **Check invoice status**: Option 8
3. **Review all projects**: Option 2
4. **Update completed projects**: Option 9

### Client Management Workflow

1. **Add new client**: Option 5
2. **View all clients**: Option 6
3. **Create project for client**: Option 1

---

## Tips

✅ **Add clients first** - Create clients before projects  
✅ **Set deadlines early** - Add deadlines when creating projects  
✅ **Regular reviews** - Check option 4 (deadlines) daily  
✅ **Track invoices** - Use option 8 to monitor payments  
✅ **Update statuses** - Keep project statuses current  

---

## Troubleshooting

### "No clients found. Please add a client first!"

**Solution:** Select option 5 to add your first client before creating projects.

---

### "Invalid date format"

**Problem:** Date entered incorrectly.

**Correct format:** `yyyy-MM-dd` (Year-Month-Day)

**Examples:**
- ❌ Wrong: `04/15/2026`, `15-04-2026`, `April 15`
- ✅ Correct: `2026-04-15`

---

### "Deadline cannot be in the past"

**Solution:** Choose today's date or a future date.

---

### "Invoice amount must be greater than zero"

**Solution:** Enter a positive number (e.g., 1500, not 0 or -100).

---

### Data not loading

1. Check if JSON files exist in application folder
2. Ensure files are valid JSON (don't edit manually)
3. Use the application to modify data

---

## What's New in v2.0.0

### New Features
- ✅ Client management system (FR7, FR8)
- ✅ Invoice tracking (FR5, FR6)
- ✅ View upcoming deadlines (FR4)
- ✅ Update project statuses (FR9)

### Technical Improvements
- Modular code architecture
- Comprehensive unit testing (25 tests)
- Separate data files (projects, clients, invoices)
- Enhanced error handling

### From v1.0.0
- Create and manage projects (FR1)
- View all projects (FR2)
- Add deadlines to projects (FR3)

---

## Summary of All Features

| # | Feature | Description |
|---|---------|-------------|
| FR1 | Create New Project | Add projects with client |
| FR2 | View All Projects | See project list |
| FR3 | Add Deadline | Set project deadlines |
| FR4 | View Upcoming Deadlines | See sorted deadline list |
| FR5 | Create Invoice | Generate invoices |
| FR6 | View Invoice Status | Track payments |
| FR7 | Add New Client | Create client records |
| FR8 | View All Clients | See client database |
| FR9 | Update Project Status | Change project status |

---

**Need help?** Check the Development Documentation or Deployment Documentation on the wiki.
