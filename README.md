# Student Management System

**CS312 - Modern Development Tools - Final Integrated Project**

## Project Description
A Windows Forms desktop system (C#, .NET 8, SQL Server, ADO.NET) for managing the students of a faculty:
students, departments, courses, enrollments, grades, weekly schedules and reports. It includes a TCP
server / client pair that lets students view their data and send enrollment requests over the network.

## Problem Definition
When student records, course enrollments and timetables are kept on paper or in separate spreadsheets, data gets
duplicated or lost, the same student can be registered twice, students can be enrolled in courses that do not match
their department or year, rooms and instructors can be double-booked, and preparing reports is slow. This project
keeps all of this data in one relational database and enforces the academic rules automatically.

## Project Objectives
- Keep student, department, course, enrollment and schedule data in one consistent database.
- Provide secure role-based access (administrator / student) with hashed passwords.
- Enforce the business rules: unique National ID, matching department / year / semester, no duplicate
  enrollment, no room or instructor time conflicts.
- Produce reports, statistics and charts, with printing and PDF / Excel export.
- Keep the user interface responsive during long operations.
- Let students communicate with the administration over a TCP/IP network.

## Target Users and Main Actors
| Actor | What the actor does |
|---|---|
| **Administrator** (registrar / student affairs) | Manages students, departments, courses, enrollments, grades and schedules; produces reports; runs the server and sends announcements |
| **Student** | Registers, views the profile and timetable, enrolls in courses; uses the network client to send enrollment requests and messages |

## Main Functional Requirements
- Login, student self-registration, change password, sign out.
- Add, view, edit, delete, search and filter students, departments, courses and schedules.
- Enroll students in courses, remove enrollments, record grades (pass mark 50).
- Weekly timetable and schedule conflict detection.
- Dashboard statistics and charts; 11 reports with search, print, PDF and Excel export.
- CSV import / export and batch report generation in the background, with progress and cancellation.
- Network: student login, courses, timetable, enrollment requests, messages, private messages and broadcasts.

## Main Modules and Features
| Module | Features |
|---|---|
| Authentication | Admin / student roles, BCrypt password hashing |
| Dashboard | Counts and GDI+ bar charts |
| Students | CRUD, search and filtering, validation, database transactions |
| Departments, Courses | CRUD, search, unique codes |
| Enrollments | Enrollment rules, grades |
| Schedules | Weekly GDI+ / grid timetable, conflict checks |
| Reports | 11 reports, print preview (GDI+), PDF, Excel |
| Background Tasks | CSV import / export, parallel reports, live statistics monitor |
| Network | Multi-client administration server and student client |

## Technologies Used
- C# / .NET 8, Windows Forms, Visual Studio 2022
- SQL Server / LocalDB, ADO.NET (`Microsoft.Data.SqlClient`), no ORM
- GDI+ (`System.Drawing`) for charts, custom cards and printing
- `async` / `await`, `Task`, `Thread`, `Parallel.ForEachAsync`, `CancellationToken`, `IProgress<T>`
- TCP/IP (`TcpListener`, `TcpClient`, `NetworkStream`), JSON messages
- Libraries: BCrypt.Net-Next, ClosedXML, QuestPDF (Community license), Serilog, Microsoft.Extensions.Hosting

## Solution Structure
| Project (in `src/`) | Purpose |
|---|---|
| `StudentManagementSystem.WinForms` | Main admin / student application |
| `StudentManagementSystem.Server` | TCP administration server |
| `StudentManagementSystem.Client` | TCP student client |
| `StudentManagementSystem.Core` | Entities, DTOs, interfaces |
| `StudentManagementSystem.Infrastructure` | ADO.NET data access |
| `StudentManagementSystem.Services` | Business rules and validation |
| `StudentManagementSystem.Network` | TCP protocol, server and client classes |

`Database/` holds the SQL scripts and a sample CSV; `docs/` holds requirement maps and test checklists.

## Build and Run Instructions
**Requirements:** Windows 10 / 11, Visual Studio 2022 (17.8+) with the **.NET desktop development** workload,
the .NET 8 SDK, SQL Server LocalDB or Express, and internet access for the first NuGet restore.

1. Clone or download the repository and open `StudentManagementSystem.sln`.
2. *Build -> Build Solution* (`Ctrl+Shift+B`).
3. Set **StudentManagementSystem.WinForms** as the startup project and press **F5** (or run `Run.bat`).

## Database Setup Instructions
The database is created automatically on the first run by the scripts in `Database/`
(only when the database / tables are missing). To create it manually in SSMS, run in order:
1. `Database/01_CreateDatabase.sql`
2. `Database/02_CreateTables.sql`
3. `Database/03_SeedData.sql` (roles, faculty, departments, admin, sample students / courses / schedules / enrollments)

Connection string: `appsettings.json` of the **WinForms** and **Server** projects -> `ConnectionStrings:DefaultConnection`
(default: LocalDB + Windows authentication, no password in the repository). Both programs must use the same database.
For SQL Server Express: `Server=.\\SQLEXPRESS;Database=StudentManagementSystemDb;Trusted_Connection=True;TrustServerCertificate=True`.

| Role | Login | Password |
|---|---|---|
| Admin | `admin` | `Admin@12345` |
| Student | `202600001` ... `202600008` | `Student@123` |

## Server Startup Instructions
**Visual Studio:** right-click the solution -> *Configure Startup Projects* -> *Multiple startup projects* ->
set **StudentManagementSystem.Server** and **StudentManagementSystem.Client** to *Start*, then press F5.

**Script:** run `RunNetworkDemo.bat` (builds once, then starts one server and two clients).

In the **Server** window keep port **5050** and press **Start Server**. The window lists the connected clients and
the log, and provides **Broadcast to all**, **Send to selected**, **Disconnect selected** and **Stop Server**.

## Client Connection Instructions
1. Start the server first.
2. In the **Client** window enter the server address and port, then press **Connect**.
3. Log in with a student account (for example `202600001` / `Student@123`).
4. Use *My enrollments*, *Available courses* (select a course -> **Send enrollment request**), *Timetable* and *Messages*.

A second client: right-click the Client project -> *Debug* -> *Start New Instance*.

## Required IP Address and Port Configuration
| Setup | Server address | TCP port |
|---|---|---|
| Server and clients on the same PC | `127.0.0.1` | `5050` |
| Clients on another PC in the same network | IPv4 address of the server PC (run `ipconfig` on it) | `5050` |

The server listens on all network interfaces. Any free port from 1 to 65535 can be used if the server and client
use the same one. For a second PC, allow the server through Windows Firewall. Only the server PC needs the database.

## Multithreading and Asynchronous Programming
Main application, *Background Tasks* page:

- **Import students from CSV** (`Database/sample_students_import.csv`, 40 students): runs with `Task.Run`, reports real progress with
  `IProgress<T>/Progress<T>` (progress bar, percentage, state label: Ready / Processing / Completed / Cancelled / Failed),
  supports **cancellation** (`CancellationTokenSource`, `ThrowIfCancellationRequested`), restores the controls in `finally`.
- **Export students to CSV**: streaming `async` file writing, cancellable, a cancelled/failed export deletes the partial file.
- **Generate all reports**: creates PDF + Excel files; the per-student reports run in parallel (`Parallel.ForEachAsync`, 3 at a time)
  with `Interlocked` counters and a `lock`-protected statistics object (race condition prevention).
- **Live statistics monitor**: an explicit worker `Thread` that reads the database every 3 seconds and updates the window with
  `BeginInvoke` (`UiThread.Post`), stopped with a cancellation token.
- Thread-safe GUI updates: `Helpers/UiThread.cs` (`InvokeRequired`, `BeginInvoke`, `Invoke`); cross-thread checks are never disabled.
- The whole application uses `async/await` for database access, so the window never freezes.

## Network Application Features
- TCP client/server with `TcpListener`, `AcceptTcpClientAsync`, `TcpClient`, `ConnectAsync`, `NetworkStream`, `ReadAsync`, `WriteAsync`.
- Messages are JSON encoded as UTF-8 with a 4-byte length prefix (message framing over the TCP byte stream).
- Student requests / administration notifications: login, courses, timetable, **enrollment requests** (processed by the normal
  enrollment business rules and the SQL Server database), messages to the administration, private messages, **broadcast announcements**,
  echo test, server notifications.
- Multi-client server: one receive `Task` per client, connected-client list protected by a `lock`, per-client write lock so messages are never interleaved.
- Continuous communication on one connection, remote disconnection detection, graceful stop / disconnect, reconnect, input validation,
  `SocketException` / `IOException` handling (server not running, wrong address or port, port in use, connection lost, server shutdown).

## Documentation
- `docs/CS312_Requirements_Map.md` - database / ADO.NET requirements and where they are implemented.
- `docs/CS312_Multithreading_Network_Map.md` - multithreading and network requirements.
- `docs/TESTING.md`, `docs/TESTING_NETWORK.md` - manual test checklists.

Exceptions are handled in the UI, data and network layers. Logs of the main application are written to `logs/`
(passwords and national IDs are not logged).
