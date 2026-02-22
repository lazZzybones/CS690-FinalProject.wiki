Welcome to the CS690-FinalProject wiki!

# Freelance Management System - Project Requirements

## Assigned Scenario

### A Day in the Life of Taylor

**Morning**

Taylor starts the day with a coffee and a long to-do list for freelance projects. There's a logo design for one client, content writing for another, and an overdue invoice to send. "Where do I even start?" Taylor mutters, staring at the scribbled notes. Taylor grabs a notebook to organize tasks but gets distracted by an email asking for an update on a project.

**Late Morning**

After finishing a meeting with a new client, Taylor checks the calendar. There are deadlines looming, but which one comes first? Flipping through notes doesn't help much. "I really need to track these deadlines better," Taylor sighs, opening yet another blank spreadsheet that will likely remain unused.

**Lunch**

During lunch, Taylor chats with a friend who's also a freelancer. "I track all my tasks, deadlines, and payments in one place," the friend says. Taylor nods, thinking about how many invoices are still unpaid. "I should start tracking this stuff too," Taylor thinks but feels overwhelmed by the idea of managing everything manually.

**Afternoon**

Back at the desk, Taylor juggles three tasks at once: sending a draft to one client, brainstorming ideas for another, and replying to a third about a delayed payment. "Didn't I send that invoice last week?" Taylor wonders, scrolling through emails to check.

**Evening**

As the day winds down, Taylor looks at the scattered sticky notes and reminders on the desk. Some tasks are done, some are forgotten, and some have fallen through the cracks. "If only I had a way to stay on top of all this," Taylor mutters before calling it a night.

---

## Business Requirement

**BR:** Develop a console-based freelance management system that enables freelancers to efficiently organize their projects, track deadlines, manage client invoicing, and maintain all work-related information in a centralized, accessible manner to reduce chaos and improve productivity.

---

## Use Cases

### UC1: Manage Projects (Priority: High)

Enable freelancers to create, view, update, and organize their ongoing projects with associated client information and status tracking.

**Associated Functional Requirements:**
- [FR1: Create New Project](#) - Priority: High
- [FR2: View All Projects](#) - Priority: High
- [FR3: Update Project Status](#) - Priority: Medium

**Associated Non-Functional Requirements:**
- [NFR1: System Usability](#) - Priority: High

---

### UC2: Track Deadlines (Priority: High)

Allow freelancers to set, view, and receive notifications about upcoming project deadlines to prevent missed deliverables.

**Associated Functional Requirements:**
- [FR4: Add Deadline to Project](#) - Priority: High
- [FR5: View Upcoming Deadlines](#) - Priority: High

**Associated Non-Functional Requirements:**
- [NFR1: System Usability](#) - Priority: High

---

### UC3: Handle Invoicing (Priority: High)

Provide functionality to create, track, and manage invoices for clients, including payment status monitoring.

**Associated Functional Requirements:**
- [FR6: Create Invoice](#) - Priority: High
- [FR7: View Invoice Status](#) - Priority: High
- [FR8: Mark Invoice as Paid](#) - Priority: Medium

**Associated Non-Functional Requirements:**
- [NFR1: System Usability](#) - Priority: High

---

### UC4: Manage Clients (Priority: Medium)

Enable freelancers to maintain a directory of clients with contact information and project history.

**Associated Functional Requirements:**
- [FR9: Add New Client](#) - Priority: Medium
- [FR10: View All Clients](#) - Priority: Medium

**Associated Non-Functional Requirements:**
- [NFR1: System Usability](#) - Priority: High

---

### UC5: Monitor Work Overview (Priority: Low)

Allow freelancers to get a quick overview of their current workload by viewing all projects, deadlines, and invoices in one place.

**Associated Functional Requirements:**
- [FR2: View All Projects](#) - Priority: High (supports overview)
- [FR5: View Upcoming Deadlines](#) - Priority: High (supports overview)
- [FR7: View Invoice Status](#) - Priority: High (supports overview)

**Associated Non-Functional Requirements:**
- [NFR1: System Usability](#) - Priority: High

---

## Functional Requirements (Issues)

| ID | Requirement | Use Case | Priority | Issue Link |
|----|-------------|----------|----------|------------|
| FR1 | Create New Project | UC1 | High | [Issue #1](#) |
| FR2 | View All Projects | UC1 | High | [Issue #2](#) |
| FR3 | Update Project Status | UC1 | Medium | [Issue #3](#) |
| FR4 | Add Deadline to Project | UC2 | High | [Issue #4](#) |
| FR5 | View Upcoming Deadlines | UC2 | High | [Issue #5](#) |
| FR6 | Create Invoice | UC3 | High | [Issue #6](#) |
| FR7 | View Invoice Status | UC3 | High | [Issue #7](#) |
| FR8 | Mark Invoice as Paid | UC3 | Medium | [Issue #8](#) |
| FR9 | Add New Client | UC4 | Medium | [Issue #9](#) |
| FR10 | View All Clients | UC4 | Medium | [Issue #10](#) |

---

## Non-Functional Requirements (Issues)

| ID | Requirement | Description | Priority | Issue Link |
|----|-------------|-------------|----------|------------|
| NFR1 | System Usability | The system must be intuitive and easy to navigate with clear menu options and minimal learning curve | High | [Issue #11](#) |

---

## Constraints

The following hard constraints apply to this project:

1. **User Interface**: The UI will be console-based (command-line interface)
2. **Platform**: Must use .NET version 10 (latest version)
3. **Programming Language**: C#
4. **Data Storage**: File-based storage (no database required)

---

## Prototype

[Link to Prototype Page](Prototype.md) - Visual mockups of the console interface created in Excalidraw

*The prototype demonstrates:*
- Main menu navigation structure
- Project listing and detail views
- Invoice management interface
- Deadline tracking display
- Report generation output

---

## Prioritization

### Use Case Prioritization

**High Priority:**
- **UC1: Manage Projects** - This is the core functionality. Without the ability to create and organize projects, the system cannot serve its fundamental purpose. This addresses Taylor's main pain point of scattered project information.
- **UC2: Track Deadlines** - Critical for preventing missed deliverables, which directly impacts Taylor's professional reputation and client relationships. This solves the "which deadline comes first?" problem.
- **UC3: Handle Invoicing** - Essential for business operations and cash flow management. Taylor's scenario shows multiple unpaid invoices, making this a high-priority business need.

**Medium Priority:**
- **UC4: Manage Clients** - Important for organization but can function with basic information initially. Taylor can still track projects without a sophisticated client management system.

**Low Priority:**
- **UC5: Monitor Work Overview** - This is essentially combining the viewing features from other use cases. While helpful for getting a quick snapshot, it doesn't add new functionality - Taylor can already view projects, deadlines, and invoices separately.

### Functional Requirements Prioritization

**High Priority (FR1, FR2, FR4, FR5, FR6, FR7):**
These requirements enable the minimum viable product. They allow Taylor to:
- Create and view projects (FR1, FR2)
- Set and check deadlines (FR4, FR5)
- Create and monitor invoices (FR6, FR7)

Without these, the system cannot address Taylor's core problems from the scenario.

**Medium Priority (FR3, FR8, FR9, FR10):**
These enhance usability and provide better organization:
- Status updates and payment tracking (FR3, FR8)
- Client management basics (FR9, FR10)

These improve the system but aren't blocking for initial use.

### Non-Functional Requirements Prioritization

**High Priority (NFR1):**
- **NFR1 (Usability)** - Taylor is overwhelmed by complexity. If the system isn't intuitive, it won't be adopted and will become another "unused spreadsheet." This is critical for user adoption.

---

## Summary

This Freelance Management System directly addresses the chaos in Taylor's daily workflow by providing:
1. A single, centralized place for all project information
2. Clear deadline visibility to prevent missed deliverables
3. Invoice tracking to improve cash flow management
4. An intuitive console interface that's faster than scattered notes

The prioritization ensures that Iteration 1 delivers immediate value by focusing on the core pain points identified in Taylor's scenario, while subsequent iterations add polish and advanced features.
