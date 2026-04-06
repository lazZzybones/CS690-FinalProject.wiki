# Development Documentation - v2.0.0

**Freelance Management System**

---

## Technology Stack

- **Language:** C#
- **Framework:** .NET 10.0
- **Architecture:** Layered/Modular
- **Testing:** xUnit
- **Data Storage:** JSON files
- **Platform:** Console application

---

## Project Structure

```
FreelanceManagementSystem/
├── Models/                  # Data models (4 classes)
│   ├── Client.cs
│   ├── Deadline.cs
│   ├── Invoice.cs
│   └── Project.cs
├── Services/                # Business logic (4 services)
│   ├── ClientService.cs    ← MODULE 1
│   ├── ProjectService.cs   ← MODULE 2
│   ├── InvoiceService.cs   ← MODULE 3
│   └── DeadlineService.cs
├── Data/                    # Data persistence
│   └── DataManager.cs
├── UI/                      # User interface
│   └── ConsoleUI.cs
├── Tests/                   # Unit tests
│   ├── ClientServiceTests.cs
│   ├── ProjectServiceTests.cs
│   ├── InvoiceServiceTests.cs
│   └── Tests.csproj
├── Program.cs               # Entry point
└── FreelanceManagementSystem.csproj
```

---

## Architecture

### Layered Architecture (4 Layers)

```
┌─────────────────────────┐
│   Presentation Layer    │  Program.cs, ConsoleUI.cs
├─────────────────────────┤
│   Business Logic Layer  │  Services/ (4 services)
├─────────────────────────┤
│   Data Access Layer     │  DataManager.cs
├─────────────────────────┤
│   Data Models Layer     │  Models/ (4 models)
└─────────────────────────┘
```

### Design Principles

- **Separation of Concerns** - Each layer has specific responsibility
- **Single Responsibility** - Each class does one thing
- **Dependency Injection** - Services injected into UI
- **Testability** - Business logic isolated and testable

---

## The 3 Main Modules

These are the core service modules that implement business logic:

### 1. ClientService (MODULE 1)

**File:** `Services/ClientService.cs`

**Responsibility:** Manages all client-related operations

**Key Methods:**
- `AddClient(name, email, phone, company)` - Creates new client with validation
- `GetAllClients()` - Returns list of all clients
- `GetClientById(id)` - Finds specific client
- `GetClientByIndex(index)` - Gets client by list position
- `GetClientCount()` - Returns total number of clients

**Validation:**
- Client name cannot be empty
- Email cannot be empty

**Tests:** `ClientServiceTests.cs` (7 tests)

---

### 2. ProjectService (MODULE 2)

**File:** `Services/ProjectService.cs`

**Responsibility:** Manages all project-related operations

**Key Methods:**
- `CreateProject(name, clientId, description)` - Creates new project
- `GetAllProjects()` - Returns all projects
- `AddDeadlineToProject(projectId, dueDate, description)` - Adds deadline
- `UpdateProjectStatus(projectId, newStatus)` - Changes project status
- `GetProjectById(id)` - Finds specific project
- `GetProjectCount()` - Returns total projects

**Validation:**
- Project name cannot be empty
- Client ID cannot be empty
- Deadline must be today or future
- Status must be: "In Progress", "Completed", "On Hold", or "Cancelled"

**Tests:** `ProjectServiceTests.cs` (8 tests)

---

### 3. InvoiceService (MODULE 3)

**File:** `Services/InvoiceService.cs`

**Responsibility:** Manages all invoice-related operations

**Key Methods:**
- `CreateInvoice(projectId, clientId, amount, dueDate)` - Generates invoice
- `GetAllInvoices()` - Returns all invoices
- `GetUnpaidInvoices()` - Filters unpaid invoices
- `GetPaidInvoices()` - Filters paid invoices
- `GetOverdueInvoices()` - Filters overdue invoices
- `MarkAsPaid(invoiceId)` - Updates payment status
- `GetTotalRevenue()` - Calculates total paid
- `GetOutstandingAmount()` - Calculates total unpaid

**Features:**
- Auto-generates invoice numbers: `INV-YYYYMM-XXXX`
- Tracks invoice counter automatically
- Validates amount > 0
- Validates due date not in past

**Tests:** `InvoiceServiceTests.cs` (10 tests)

---

### 4. DeadlineService (Support Module)

**File:** `Services/DeadlineService.cs`

**Responsibility:** Deadline tracking and filtering

**Key Methods:**
- `GetUpcomingDeadlines()` - Returns sorted list of all deadlines
- `GetOverdueDeadlines()` - Filters overdue only
- `GetTodayDeadlines()` - Filters today's deadlines
- `GetThisWeekDeadlines()` - Filters next 7 days

**Note:** Works with ProjectService to access project deadlines

---

## Data Models

### Client Model

```csharp
public class Client
{
    public string Id { get; set; }           // Auto-generated GUID
    public string Name { get; set; }         // Required
    public string Email { get; set; }        // Required
    public string Phone { get; set; }
    public string Company { get; set; }
    public DateTime CreatedDate { get; set; } // Auto-set to now
}
```

### Project Model

```csharp
public class Project
{
    public string Id { get; set; }           // Auto-generated GUID
    public string Name { get; set; }         // Required
    public string ClientId { get; set; }     // Required, references Client
    public string Description { get; set; }
    public string Status { get; set; }       // Default: "In Progress"
    public DateTime CreatedDate { get; set; } // Auto-set to now
    public Deadline? Deadline { get; set; }  // Optional, nested object
}
```

### Invoice Model

```csharp
public class Invoice
{
    public string Id { get; set; }           // Auto-generated GUID
    public string InvoiceNumber { get; set; } // Auto-generated INV-YYYYMM-XXXX
    public string ProjectId { get; set; }    // References Project
    public string ClientId { get; set; }     // References Client
    public decimal Amount { get; set; }      // Must be > 0
    public DateTime IssueDate { get; set; }  // Auto-set to now
    public DateTime DueDate { get; set; }    // User-specified
    public bool IsPaid { get; set; }         // Default: false
}
```

### Deadline Model

```csharp
public class Deadline
{
    public string Id { get; set; }           // Auto-generated GUID
    public string ProjectId { get; set; }    // References Project
    public DateTime DueDate { get; set; }    // User-specified
    public string Description { get; set; }
    public bool IsCompleted { get; set; }    // Default: false
}
```

---

## Data Storage

### DataManager Class

**File:** `Data/DataManager.cs`

**Responsibility:** Handles all JSON file operations

**Methods:**
- `SaveProjects(List<Project>)` - Writes projects.json
- `LoadProjects()` - Reads projects.json
- `SaveClients(List<Client>)` - Writes clients.json
- `LoadClients()` - Reads clients.json
- `SaveInvoices(List<Invoice>)` - Writes invoices.json
- `LoadInvoices()` - Reads invoices.json
- `SaveAllData(projects, clients, invoices)` - Saves all three files

**Error Handling:**
- Try-catch around all file operations
- Returns empty lists on error
- Displays error messages to console

### JSON Files

**projects.json** - Array of Project objects
**clients.json** - Array of Client objects
**invoices.json** - Array of Invoice objects

**Format:** Pretty-printed JSON with indentation

**Location:** Same directory as executable

---

## User Interface

### ConsoleUI Class

**File:** `UI/ConsoleUI.cs`

**Responsibility:** All user interaction and display

**Constructor:** Receives all services via dependency injection

```csharp
public ConsoleUI(
    ProjectService projectService,
    ClientService clientService,
    InvoiceService invoiceService,
    DeadlineService deadlineService,
    DataManager dataManager)
```

**Main Methods:**
- `Run()` - Main application loop
- `ShowMainMenu()` - Displays menu
- `CreateNewProject()` - Handles FR1
- `ViewAllProjects()` - Handles FR2
- `AddDeadline()` - Handles FR3
- `ViewUpcomingDeadlines()` - Handles FR4
- `AddNewClient()` - Handles FR7
- `ViewAllClients()` - Handles FR8
- `CreateInvoice()` - Handles FR5
- `ViewInvoiceStatus()` - Handles FR6
- `UpdateProjectStatus()` - Handles FR9

**Features:**
- Color-coded output (red for overdue, green for paid)
- Box-drawing characters for visual structure
- Input validation
- Error messages
- Auto-save after operations

---

## Program Entry Point

**File:** `Program.cs`

**Flow:**
1. Initialize DataManager
2. Load existing data from JSON files
3. Initialize all services with loaded data
4. Initialize UI with services
5. Run application
6. Data auto-saved on exit

```csharp
static void Main(string[] args)
{
    var dataManager = new DataManager();
    
    var projects = dataManager.LoadProjects();
    var clients = dataManager.LoadClients();
    var invoices = dataManager.LoadInvoices();
    
    var projectService = new ProjectService(projects);
    var clientService = new ClientService(clients);
    var invoiceService = new InvoiceService(invoices);
    var deadlineService = new DeadlineService(projectService);
    
    var ui = new ConsoleUI(projectService, clientService, 
                           invoiceService, deadlineService, dataManager);
    
    ui.Run();
}
```

---

## Unit Testing

### Test Framework: xUnit

**Total Tests:** 25 tests across 3 modules

### ClientServiceTests (7 tests)

**File:** `Tests/ClientServiceTests.cs`

```csharp
[Fact] AddClient_ValidData_ShouldCreateClient
[Fact] AddClient_EmptyName_ShouldThrowException
[Fact] AddClient_EmptyEmail_ShouldThrowException
[Fact] GetAllClients_ShouldReturnAllClients
[Fact] GetClientById_ExistingClient_ShouldReturnClient
[Fact] GetClientById_NonExistingClient_ShouldReturnNull
[Fact] GetClientCount_ShouldReturnCorrectCount
```

### ProjectServiceTests (8 tests)

**File:** `Tests/ProjectServiceTests.cs`

```csharp
[Fact] CreateProject_ValidData_ShouldCreateProject
[Fact] CreateProject_EmptyName_ShouldThrowException
[Fact] CreateProject_EmptyClientId_ShouldThrowException
[Fact] GetAllProjects_ShouldReturnAllProjects
[Fact] AddDeadlineToProject_ValidData_ShouldAddDeadline
[Fact] AddDeadlineToProject_PastDate_ShouldThrowException
[Fact] UpdateProjectStatus_ValidStatus_ShouldUpdateStatus
[Fact] UpdateProjectStatus_InvalidStatus_ShouldThrowException
[Fact] GetProjectCount_ShouldReturnCorrectCount
```

### InvoiceServiceTests (10 tests)

**File:** `Tests/InvoiceServiceTests.cs`

```csharp
[Fact] CreateInvoice_ValidData_ShouldCreateInvoice
[Fact] CreateInvoice_ZeroAmount_ShouldThrowException
[Fact] CreateInvoice_NegativeAmount_ShouldThrowException
[Fact] CreateInvoice_PastDueDate_ShouldThrowException
[Fact] GetAllInvoices_ShouldReturnAllInvoices
[Fact] GetUnpaidInvoices_ShouldReturnOnlyUnpaid
[Fact] MarkAsPaid_ShouldUpdateInvoiceStatus
[Fact] GetTotalRevenue_ShouldReturnSumOfPaidInvoices
[Fact] GetOutstandingAmount_ShouldReturnSumOfUnpaidInvoices
```

### Running Tests

```bash
cd Tests
dotnet test
```

**Expected Output:**
```
Passed! - Failed: 0, Passed: 25, Skipped: 0, Total: 25
```

### Test Coverage

- ✅ All service methods tested
- ✅ Validation logic tested
- ✅ Error conditions tested
- ✅ Happy path tested
- ✅ Edge cases tested

---

## Implemented Functional Requirements

### From v1.0.0

**FR1: Create New Project**
- Service: `ProjectService.CreateProject()`
- UI: `ConsoleUI.CreateNewProject()`
- Validation: Name and ClientId required

**FR2: View All Projects**
- Service: `ProjectService.GetAllProjects()`
- UI: `ConsoleUI.ViewAllProjects()`
- Displays: All project details

**FR3: Add Deadline to Project**
- Service: `ProjectService.AddDeadlineToProject()`
- UI: `ConsoleUI.AddDeadline()`
- Validation: Date must be today or future

### New in v2.0.0

**FR4: View Upcoming Deadlines**
- Service: `DeadlineService.GetUpcomingDeadlines()`
- UI: `ConsoleUI.ViewUpcomingDeadlines()`
- Features: Sorted, color-coded, status indicators

**FR5: Create Invoice**
- Service: `InvoiceService.CreateInvoice()`
- UI: `ConsoleUI.CreateInvoice()`
- Features: Auto-numbering, validation

**FR6: View Invoice Status**
- Service: `InvoiceService.GetAllInvoices()`, `GetTotalRevenue()`, `GetOutstandingAmount()`
- UI: `ConsoleUI.ViewInvoiceStatus()`
- Features: Status colors, financial summary

**FR7: Add New Client**
- Service: `ClientService.AddClient()`
- UI: `ConsoleUI.AddNewClient()`
- Validation: Name and email required

**FR8: View All Clients**
- Service: `ClientService.GetAllClients()`
- UI: `ConsoleUI.ViewAllClients()`
- Displays: Full client database

**FR9: Update Project Status**
- Service: `ProjectService.UpdateProjectStatus()`
- UI: `ConsoleUI.UpdateProjectStatus()`
- Validation: Status must be from predefined list

---

## Building and Running

### Development

```bash
# Restore dependencies
dotnet restore

# Build
dotnet build

# Run
dotnet run

# Run tests
cd Tests
dotnet test
```

### Release Build

```bash
dotnet publish -c Release
```

Output: `bin/Release/net10.0/publish/`

---

## Error Handling

### Input Validation

- All user input validated before processing
- Empty/null checks on required fields
- Date format validation
- Amount validation (> 0)
- Status validation (from predefined list)

### Exception Handling

- Services throw `ArgumentException` for invalid input
- UI catches exceptions and displays user-friendly messages
- File operations wrapped in try-catch
- Graceful degradation on errors

### User Feedback

- ✓ Green checkmark for success
- ❌ Red X for errors
- ⚠ Yellow warning for notices
- Color coding for status indicators

---

## Code Quality

### Design Patterns

- **Dependency Injection** - Services injected into UI
- **Repository Pattern** - DataManager abstracts data access
- **Service Layer Pattern** - Business logic in services
- **Model-View-Presenter** - Separation of concerns

### SOLID Principles

- **Single Responsibility** - Each class has one job
- **Open/Closed** - Easy to extend without modifying
- **Liskov Substitution** - Models can be substituted
- **Interface Segregation** - Focused service interfaces
- **Dependency Inversion** - Depend on abstractions

### Best Practices

- Clear naming conventions
- XML documentation comments
- Consistent code formatting
- Error messages user-friendly
- Validation at service layer
- Separation of concerns

---

## Future Enhancements

Potential features for future versions:

- Database integration (SQL Server, PostgreSQL)
- Web-based UI (ASP.NET Core)
- Authentication and multi-user support
- PDF invoice generation
- Email notifications for overdue deadlines
- Reporting and analytics
- Client portal
- Time tracking integration
- Expense tracking
- Tax calculations

---

## Dependencies

**Runtime:**
- .NET 10.0 Runtime

**Development:**
- .NET 10.0 SDK

**Testing:**
- Microsoft.NET.Test.Sdk 17.8.0
- xunit 2.6.2
- xunit.runner.visualstudio 2.5.4

**No external packages** for main application (uses built-in System.Text.Json)

---

## Version History

**v2.0.0** (Current)
- Modular architecture
- 3 main service modules
- 25 unit tests
- 5 new functional requirements
- Client management
- Invoice tracking
- Enhanced deadline management

**v1.0.0**
- Initial release
- Basic project management
- Deadline tracking
- Simple console UI

---

## Contributing

This is a CS690 course project. Not accepting external contributions.

---

## License

CS690 Final Project - Educational purposes only
