# Development Documentation

**Version:** 1.0.0

---

## Technology Stack

- **Language:** C#
- **Framework:** .NET 10.0
- **Platform:** Console application
- **Data Storage:** JSON files

---

## Project Structure

```
FreelanceManagementSystem/
├── FreelanceManagementSystem.csproj   # Project config
├── Program.cs                          # UI and main menu
├── FreelanceManager.cs                 # Business logic
├── Project.cs                          # Project model
├── Deadline.cs                         # Deadline model
└── projects.json                       # Data (auto-created)
```

---

## Architecture

**3 Layers:**

1. **Presentation (Program.cs)** - Console UI and menus
2. **Business Logic (FreelanceManager.cs)** - Core functionality
3. **Data Models (Project.cs, Deadline.cs)** - Data structures

**Data Storage:** JSON serialization to `projects.json`

---

## Implemented Features

### FR1: Create New Project
- **File:** `FreelanceManager.CreateProject()`
- **Validates:** Name and client cannot be empty
- **Auto-generates:** Unique ID, sets status to "In Progress"

### FR2: View All Projects
- **File:** `FreelanceManager.ViewAllProjects()`
- **Shows:** List of all projects with details
- **Handles:** Empty list case

### FR3: Add Deadline to Project
- **File:** `FreelanceManager.AddDeadlineToProject()`
- **Validates:** Date must be today or future
- **Attaches:** Deadline object to selected project

---

## Data Models

### Project
```csharp
- Id: string
- Name: string
- ClientName: string
- Description: string
- Status: string
- CreatedDate: DateTime
- Deadline: Deadline?
```

### Deadline
```csharp
- Id: string
- ProjectId: string
- DueDate: DateTime
- Description: string
- IsCompleted: bool
```

---

## Building and Running

```bash
# Build
dotnet build

# Run
dotnet run
```

---

## Error Handling

- User input validated before processing
- Errors displayed with ❌ symbol
- Application returns to menu after errors
- Data save/load wrapped in try-catch

