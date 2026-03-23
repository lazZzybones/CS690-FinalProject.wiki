# Deployment Documentation

**Version:** 1.0.0

---

## Requirements

- **Operating System:** Windows, macOS, or Linux
- **.NET SDK or Runtime:** 10.0 or higher

---

## Step 1: Install .NET

### Check if installed:

```bash
dotnet --version
```

If you see version 10.0 or higher, skip to Step 2.

### Install .NET:

Download from: https://dotnet.microsoft.com/download

- For **development:** Install **.NET SDK 10.0**
- For **running only:** Install **.NET Runtime 10.0**

### Verify:

```bash
dotnet --version
```

---

## Step 2: Download the Application

### Option A: From GitHub Release (Recommended)

1. Go to: https://github.com/lazZzybones/CS690-FinalProject/releases
2. Download **v1.0.0** 
3. Extract the archive

### Option B: Clone Repository

```bash
git clone https://github.com/lazZzybones/CS690-FinalProject.git
cd CS690-FinalProject/FreelanceManagementSystem
```

---

## Step 3: Run the Application

### Method 1: Using dotnet run (from source)

```bash
cd FreelanceManagementSystem
dotnet run
```

### Method 2: Using published version (from release)

If you downloaded the published version:

```bash
cd FreelanceManagementSystem
dotnet FreelanceManagementSystem.dll
```

### Method 3: Build and publish yourself

```bash
cd FreelanceManagementSystem
dotnet publish -c Release
cd bin/Release/net10.0/publish
dotnet FreelanceManagementSystem.dll
```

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

Install .NET SDK or Runtime (see Step 1).

### "Could not find project file"

Make sure you're in the folder containing `FreelanceManagementSystem.csproj` or `FreelanceManagementSystem.dll`.

### Build errors

```bash
dotnet clean
dotnet restore
dotnet build
```

### Permission denied (macOS/Linux)

If running `.dll` file:

```bash
chmod +x FreelanceManagementSystem.dll
dotnet FreelanceManagementSystem.dll
```

---

## Data Storage

Your projects are saved in `projects.json` in the same folder where you run the application.

**To backup:** Copy `projects.json` to a safe location.

**To restore:** Copy `projects.json` back to the application folder.

---

## Uninstalling

Delete the application folder. That's it!

---

## Quick Reference

```bash
# Run from source code
dotnet run

# Run from published DLL
dotnet FreelanceManagementSystem.dll

# Build the project
dotnet build

# Publish the project
dotnet publish -c Release

# Clean build files
dotnet clean
```
