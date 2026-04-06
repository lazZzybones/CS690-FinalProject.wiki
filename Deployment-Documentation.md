# Deployment Documentation - v2.0.0

**Freelance Management System**

---

## System Requirements

### Operating System
- Windows 10/11
- macOS 10.15 or later
- Linux (Ubuntu 20.04+, Fedora, etc.)

### Software Requirements
- **.NET 10.0 SDK** (for development) OR
- **.NET 10.0 Runtime** (for running only)

### Hardware Requirements
- **CPU:** Any modern processor
- **RAM:** 512 MB minimum
- **Disk:** 100 MB free space
- **Display:** Console/Terminal access

---

## Step 1: Install .NET

### Check if .NET is installed

Open terminal/command prompt:

```bash
dotnet --version
```

**If you see version 10.0 or higher**, skip to Step 2.

**If not installed** or version is older, continue:

---

### Install .NET 10.0

#### Windows

1. Go to: https://dotnet.microsoft.com/download
2. Download **.NET 10.0 SDK** (or Runtime if you only want to run the app)
3. Run the installer
4. Follow the installation wizard
5. Restart terminal/command prompt

#### macOS

```bash
# Using Homebrew
brew install dotnet

# Or download from:
# https://dotnet.microsoft.com/download
```

#### Linux (Ubuntu/Debian)

```bash
# Add Microsoft package repository
wget https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb

# Install .NET SDK
sudo apt-get update
sudo apt-get install -y dotnet-sdk-10.0
```

#### Verify Installation

```bash
dotnet --version
```

Should show: `10.0.x`

---

## Step 2: Download the Application

### Option A: From GitHub Release (Recommended)

1. Go to: https://github.com/lazZzybones/CS690-FinalProject/releases
2. Find **v2.0.0** release
3. Download the source code (zip or tar.gz)
4. Extract to your preferred location

### Option B: Clone with Git

```bash
git clone https://github.com/lazZzybones/CS690-FinalProject.git
cd CS690-FinalProject
```

### Option C: Download ZIP from GitHub

1. Go to: https://github.com/lazZzybones/CS690-FinalProject
2. Click green "Code" button
3. Select "Download ZIP"
4. Extract to your preferred location

---

## Step 3: Navigate to Project Directory

Open terminal/command prompt and navigate to the project:

```bash
cd path/to/FreelanceManagementSystem/FreelanceManagementSystem
```

**Example:**
```bash
# Windows
cd C:\Users\YourName\Downloads\FreelanceManagementSystem\FreelanceManagementSystem

# macOS/Linux
cd ~/Downloads/FreelanceManagementSystem/FreelanceManagementSystem
```

**Verify you're in the right directory:**

```bash
ls
# or on Windows:
dir
```

You should see:
- `Models/` folder
- `Services/` folder
- `Data/` folder
- `UI/` folder
- `Tests/` folder
- `Program.cs`
- `FreelanceManagementSystem.csproj`

---

## Step 4: Run the Application

### Method 1: Direct Run (Easiest)

```bash
dotnet run
```

The application will:
1. Restore any needed packages
2. Build the project
3. Start the application

**First run may take 10-30 seconds while packages download.**

---

### Method 2: Build Then Run

```bash
# Build first
dotnet build

# Then run
dotnet run
```

---

### Method 3: Published Version

If you want a standalone executable:

```bash
# Publish
dotnet publish -c Release

# Navigate to output
cd bin/Release/net10.0/publish

# Run
dotnet FreelanceManagementSystem.dll
```

---

## Step 5: Using the Application

Once running, you'll see:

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

Select an option: _
```

**Enter number (0-9)** to select an option.

---

## Data Files

The application creates JSON files to store your data:

**Location:** Same directory as the application

**Files:**
- `projects.json` - Your projects
- `clients.json` - Your clients
- `invoices.json` - Your invoices

**Important:**
- Created automatically on first use
- Updated automatically when you make changes
- Loaded automatically when you start the app

---

## Backing Up Your Data

### Manual Backup

Copy the JSON files:

```bash
# Windows
copy projects.json backup\projects_backup_2026-04-06.json
copy clients.json backup\clients_backup_2026-04-06.json
copy invoices.json backup\invoices_backup_2026-04-06.json

# macOS/Linux
cp projects.json backup/projects_backup_2026-04-06.json
cp clients.json backup/clients_backup_2026-04-06.json
cp invoices.json backup/invoices_backup_2026-04-06.json
```

### Restoring from Backup

Replace the current files with backup:

```bash
# Windows
copy backup\projects_backup_2026-04-06.json projects.json
copy backup\clients_backup_2026-04-06.json clients.json
copy backup\invoices_backup_2026-04-06.json invoices.json

# macOS/Linux
cp backup/projects_backup_2026-04-06.json projects.json
cp backup/clients_backup_2026-04-06.json clients.json
cp backup/invoices_backup_2026-04-06.json invoices.json
```

---

## Running Tests

To verify the application is working correctly:

```bash
# Navigate to Tests folder
cd Tests

# Run all tests
dotnet test
```

**Expected output:**
```
Passed! - Failed: 0, Passed: 25, Skipped: 0, Total: 25
```

All 25 tests should pass ✅

---

## Troubleshooting

### "dotnet command not found"

**Problem:** .NET is not installed or not in PATH

**Solution:**
1. Install .NET SDK (see Step 1)
2. Restart terminal
3. Verify: `dotnet --version`

---

### "Could not find project or directory"

**Problem:** Wrong directory

**Solution:**
```bash
# Check where you are
pwd  # macOS/Linux
cd   # Windows

# Navigate to correct directory
cd FreelanceManagementSystem/FreelanceManagementSystem
```

---

### Build errors

**Solution:**
```bash
# Clean build artifacts
dotnet clean

# Restore packages
dotnet restore

# Build again
dotnet build
```

---

### "You must install or update .NET to run this application"

**Problem:** .NET 10.0 is not installed

**Solution:**
1. Install .NET 10.0 Runtime or SDK
2. Download from: https://dotnet.microsoft.com/download/dotnet/10.0

---

### Tests failing

**Solution:**
```bash
cd Tests

# Clean
dotnet clean

# Restore
dotnet restore

# Run tests
dotnet test
```

---

### Data files corrupted

**Problem:** JSON files are invalid

**Solution:**
1. Delete the corrupted JSON file(s)
2. Restart application
3. Empty files will be created automatically
4. Re-enter your data

**Or restore from backup if available.**

---

### Permission errors (Linux/macOS)

**Problem:** No permission to create files

**Solution:**
```bash
# Make sure you have write permissions
chmod +w .

# Or run from your home directory
cd ~/FreelanceManagementSystem
```

---

## Uninstalling

### Remove Application

Simply delete the `FreelanceManagementSystem` folder.

```bash
# Windows
rmdir /s FreelanceManagementSystem

# macOS/Linux
rm -rf FreelanceManagementSystem
```

### Remove .NET (Optional)

**Windows:**
1. Control Panel → Programs → Uninstall a program
2. Find ".NET SDK" or ".NET Runtime"
3. Uninstall

**macOS:**
```bash
# If installed via Homebrew
brew uninstall dotnet
```

**Linux:**
```bash
sudo apt-get remove dotnet-sdk-10.0
```

---

## Performance Notes

### Startup Time
- First run: 10-30 seconds (package restore)
- Subsequent runs: 1-3 seconds

### Memory Usage
- Typical: 20-40 MB RAM
- Maximum: 100 MB with large data sets

### Disk Usage
- Application: ~50 MB
- Data files: Varies (typically < 1 MB for normal use)

---

## Multi-Platform Support

### Windows
- ✅ Fully supported
- Tested on Windows 10, Windows 11

### macOS
- ✅ Fully supported
- Tested on macOS Monterey, Ventura
- Both Intel and Apple Silicon (M1/M2)

### Linux
- ✅ Fully supported
- Tested on Ubuntu 22.04, Fedora 38
- Should work on any Linux with .NET 10.0

---

## Network Requirements

**None** - This is a fully offline application.

- No internet connection required to run
- No external APIs or services
- All data stored locally

**Internet only needed for:**
- Initial .NET SDK download
- Initial package restore (first run only)

---

## Security Considerations

### Data Storage
- All data stored in plain JSON files
- No encryption by default
- Files readable by anyone with file system access

### Recommendations
- Store data files in protected directory
- Regular backups
- Do not store sensitive information in descriptions
- Use file system permissions to restrict access

### No Authentication
- No login system
- Anyone with access to the computer can use the app
- Single-user design

---

## Quick Reference Commands

```bash
# Install .NET (Linux)
sudo apt-get install dotnet-sdk-10.0

# Navigate to project
cd FreelanceManagementSystem/FreelanceManagementSystem

# Run application
dotnet run

# Run tests
cd Tests
dotnet test

# Build release version
dotnet publish -c Release

# Clean build
dotnet clean

# Restore packages
dotnet restore
```

---

## Getting Help

### Documentation
- **User Documentation:** How to use the application
- **Development Documentation:** Technical details
- **This Document:** Installation and deployment

### GitHub
- Repository: https://github.com/lazZzybones/CS690-FinalProject
- Issues: Report problems
- Wiki: Additional documentation

### .NET Resources
- Official .NET documentation: https://docs.microsoft.com/dotnet
- .NET CLI documentation: https://docs.microsoft.com/dotnet/core/tools

---

## Version Information

**Application Version:** 2.0.0  
**.NET Version:** 10.0  
**Release Date:** April 2026  
**Last Updated:** April 6, 2026

---

## Change Log

### v2.0.0 (Current)
- Modular architecture
- Client management
- Invoice tracking
- Enhanced deadline management
- 25 unit tests
- 5 new features

### v1.0.0
- Initial release
- Basic project management
- Simple deadline tracking
- Console UI

---

**For usage instructions, see User Documentation.**  
**For technical details, see Development Documentation.**
