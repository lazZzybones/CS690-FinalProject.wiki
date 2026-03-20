# Deployment Documentation

**Version:** 1.0.0

---

## Requirements

- **Operating System:** Windows, macOS, or Linux
- **.NET SDK:** 10.0 or higher

---

## Step 1: Install .NET SDK

### Check if installed:

```bash
dotnet --version
```

If you see version 10.0 or higher, skip to Step 2.

### Install .NET SDK:

Download from: https://dotnet.microsoft.com/download

Choose **.NET SDK 10.0** for your operating system and install.

### Verify:

```bash
dotnet --version
```

---

## Step 2: Download the Application

### Option A: From GitHub Release

1. Go to: https://github.com/lazZzybones/CS690-FinalProject
2. Click "Releases"
3. Download **v1.0.0** source code (zip)
4. Extract to your preferred location

### Option B: Clone Repository

```bash
git clone https://github.com/lazZzybones/CS690-FinalProject.git
cd CS690-FinalProject/FreelanceManagementSystem
```

---

## Step 3: Navigate to Project

Open terminal and navigate to the folder:

```bash
cd path/to/FreelanceManagementSystem
```

The folder should contain:
- `FreelanceManagementSystem.csproj`
- `Program.cs`
- `FreelanceManager.cs`
- `Project.cs`
- `Deadline.cs`

---

## Step 4: Run the Application

```bash
dotnet run
```

That's it! The application will start.

---

## What You'll See

```
╔═══════════════════════════════════════════════════════════════╗
║        FREELANCE MANAGEMENT SYSTEM v1.0.0                    ║
╚═══════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────┐
│           MAIN MENU                     │
├─────────────────────────────────────────┤
│ 1. Create New Project                   │
│ 2. View All Projects                    │
│ 3. Add Deadline to Project              │
│ 4. Exit                                 │
└─────────────────────────────────────────┘
```

---

## Troubleshooting

### "dotnet command not found"

Install .NET SDK (see Step 1).

### "Could not find project file"

Make sure you're in the correct folder with `FreelanceManagementSystem.csproj`.

### Build errors

```bash
dotnet clean
dotnet restore
dotnet build
```

---

## Data Location

Your data is saved in `projects.json` in the same folder as the application.

**To backup:** Copy `projects.json` to a safe location.

---

## Uninstalling

Delete the `FreelanceManagementSystem` folder.

---

## Quick Commands

```bash
# Navigate to project
cd FreelanceManagementSystem

# Run
dotnet run

# Build only
dotnet build

# Clean build files
dotnet clean
```
