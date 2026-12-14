# Legacy ContosoUniversity discovery

## Summary

ContosoUniversity manages students, courses, instructors and departments, and shows student enrollment statistics (`Views/Shared/_Layout.cshtml:18-24`, `Controllers/HomeController.cs:16-26`). Staff can attach an image to a course and receive notifications of record changes (`Controllers/CoursesController.cs:44-104`, `Controllers/NotificationsController.cs:11-40`). The application uses a Windows-hosted web application, a local SQL database, local image files and a Windows message queue (`ContosoUniversity.csproj:16-22,58-65`, `Web.config:10-19`, `Controllers/CoursesController.cs:73-88`). The legacy solution builds on the inspected Windows environment, but its package restore reports a security advisory and the solution contains no test project (`ContosoUniversity.sln:5-6`; build results below).

## System context

```mermaid
flowchart LR
    U[Browser users / staff]
    subgraph APP["ContosoUniversity: ASP.NET MVC application on IIS Express"]
        S[Students]
        C[Courses]
        I[Instructors]
        D[Departments]
        E[Enrollment statistics]
        N[Notifications]
    end
    DB[(SQL Server LocalDB)]
    FS[(Local teaching-material images)]
    Q[("Windows MSMQ private queue")]
    U -->|manage and view| S & C & I & D
    U -->|view statistics| E
    U -->|upload images| C
    U -->|poll notifications| N
    S & C & I & D -->|read and write| DB
    E -->|read| DB
    C -->|save, replace, delete| FS
    S & C & I & D -->|enqueue change notifications| Q
    Q -->|destructive receive| N
```

Evidence: routes and navigation (`App_Start/RouteConfig.cs:12-16`, `Views/Shared/_Layout.cshtml:18-24`); data access (`Data/SchoolContextFactory.cs:8-14`, `Data/SchoolContext.cs:14-22`); statistics (`Controllers/HomeController.cs:16-26`); files (`Controllers/CoursesController.cs:47-103,130-195,221-246`); queue (`Controllers/BaseController.cs:10-29`, `Services/NotificationService.cs:14-29,39-76`, `Controllers/NotificationsController.cs:11-28`). IIS Express is the project setting, not a claim about every deployment (`ContosoUniversity.csproj:18`).

## Components

| Component | Path | Responsibility | Entry points |
|---|---|---|---|
| Startup and routing | `Global.asax.cs:14-34`, `App_Start/RouteConfig.cs:8-16` | Register MVC and initialize the database. | Application start; `/{controller}/{action}/{id}`, default `Home/Index`. |
| Students | `Controllers/StudentsController.cs:15-59,63-77,81-219`, `Views/Students/` | Search, sort, page and maintain students; display enrollments. | `Students/Index`, `Details`, `Create`, `Edit`, `Delete`. |
| Courses and uploads | `Controllers/CoursesController.cs:16-30,37-108,111-249`, `Views/Courses/` | Maintain courses and their teaching-material images. | `Courses/Index`, `Details`, `Create`, `Edit`, `Delete`. |
| Instructors | `Controllers/InstructorsController.cs:16-40,72-87,128-203,209-247`, `Views/Instructors/` | Maintain instructors, offices and course assignments; the index has an enrollment section that is omitted on a fresh course-selection request (BH-11). | `Instructors/Index`, `Create`, `Edit`, `Delete`. |
| Departments | `Controllers/DepartmentsController.cs:14-18,40-53,81-132,137-162`, `Views/Departments/` | Maintain departments and administrators, including concurrency handling. | `Departments/Index`, `Create`, `Edit`, `Delete`. |
| Statistics | `Controllers/HomeController.cs:16-26`, `Views/Home/About.cshtml:9-23` | Count students by enrollment date. | `Home/About`. |
| Persistence | `Data/SchoolContext.cs:8-74`, `Data/SchoolContextFactory.cs:8-14`, `Data/DbInitializer.cs:10-16` | Map entities to SQL Server; create and seed the database. | Context factory; initializer at application start. |
| Notifications | `Controllers/BaseController.cs:10-29`, `Services/NotificationService.cs:14-97`, `Controllers/NotificationsController.cs:11-57`, `Scripts/notifications.js:19-41` | Send entity-change messages and poll the queue. | Entity create/update/delete actions; `Notifications/GetNotifications`, `MarkAsRead`, `Index`. |

## External dependencies

| Dependency | How it is used | Authentication method | Configuration keys | Evidence |
|---|---|---|---|---|
| SQL Server LocalDB and EF Core SQL Server | Application data and startup initialization. | Windows integrated security in the checked-in connection configuration. | `connectionStrings:DefaultConnection` | `Web.config:10-12`, `Global.asax.cs:25-34`, `Data/SchoolContextFactory.cs:8-14`, `packages.config` |
| Windows MSMQ | Local private queue for JSON entity-change messages. | Windows queue permissions; a newly created queue grants `Everyone` full control. | `appSettings:NotificationQueuePath`, with a code fallback | `Web.config:18-19`, `Services/NotificationService.cs:14-31,39-61` |
| Local file system | Stores course images beneath the web application. | Application process filesystem permissions; deployment-specific identity is unknown. | No separate storage key; upload directory is hard-coded. | `Controllers/CoursesController.cs:73-88`, `TEACHING_MATERIAL_UPLOAD.md:41-64` |
| IIS Express / ASP.NET MVC 5 | Local development web host and MVC request processing. | Project configures Windows authentication and disables anonymous authentication for IIS Express; other hosting configuration is unknown. | `UseIISExpress`, `IISExpressWindowsAuthentication`, `IISExpressAnonymousAuthentication`; `system.web/httpRuntime` | `ContosoUniversity.csproj:16-22,58-83`, `Web.config:24-31` |
| NuGet package feed | Restores `packages.config` dependencies at build time. | Feed access in the observed restore required no configured credential in this document; other feeds are environment-specific. | NuGet configuration outside the application; `packages.config` | `packages.config`, restore result below |

## Data model

| Entity / table | Keys, fields and relationships | Evidence |
|---|---|---|
| `Person`, `Student`, `Instructor` | `ID`; required first and last names. Students and instructors share a `Person` table with a discriminator; student has enrollment date, instructor has hire date. | `Models/Person.cs:6-19`, `Models/Student.cs:8-18`, `Models/Instructor.cs:8-19`, `Data/SchoolContext.cs:47-53` |
| `Course` | Manually assigned `CourseID`, title, credits, `DepartmentID`, image path; has enrollments and instructor assignments. | `Models/Course.cs:7-27` |
| `Department` | `DepartmentID`, name, budget, start date, optional administrator `InstructorID`, concurrency `RowVersion`; has courses. | `Models/Department.cs:8-30` |
| `Enrollment` | `EnrollmentID`, `CourseID`, `StudentID`, nullable grade; connects a student and a course. | `Models/Enrollment.cs:5-19` |
| `CourseAssignment` | Composite (`CourseID`, `InstructorID`) links courses and instructors. | `Models/CourseAssignment.cs:8-13`, `Data/SchoolContext.cs:55-68` |
| `OfficeAssignment` | `InstructorID` is the key and one-to-one instructor foreign key; contains office location. | `Models/OfficeAssignment.cs:6-14`, `Data/SchoolContext.cs:70-74` |
| `Notification` | Model is mapped to a table, but the notification service sends and receives queue messages and does not implement read-state persistence. | `Models/Notification.cs`, `Data/SchoolContext.cs:22,45`, `Services/NotificationService.cs:39-94` |

## Business rules

| ID | Rule | Implementation | Confidence |
|---|---|---|---|
| BR-01 | First and last names are required and each is limited to 50 characters. | `Models/Person.cs:10-19` | High |
| BR-02 | Student enrollment date is required, defaults to today on the create form, and create/edit reject dates before 1753-01-01 or after 9999-12-31. | `Models/Student.cs:10-16`, `Controllers/StudentsController.cs:81-106,147-160` | High |
| BR-03 | Course numbers are supplied rather than database-generated; course title length is 3–50 when supplied and credits are 0–5. Department name length is 3–50 when supplied. | `Models/Course.cs:9-17`, `Models/Department.cs:10-13` | High |
| BR-04 | Student search matches first or last name, supports name/date ordering, and uses pages of 10; a new search resets the page. | `Controllers/StudentsController.cs:15-59` | High |
| BR-05 | A course image is optional; a nonempty upload reaching controller validation must have one of the specified image extensions and be at most 5 MiB. Validation checks the filename extension, not the file contents; requests over 10 MiB are rejected before controller validation. | `Controllers/CoursesController.cs:47-70,130-153`, `Web.config:31,38` | High |
| BR-06 | Replacing a course image attempts to delete the old file before saving the new one; deleting a course attempts to delete its image but continues on file-delete error. | `Controllers/CoursesController.cs:165-185,221-246` | High |
| BR-07 | A conflicting department edit reports the current database values for changed fields and prompts for retry; a deleted record is reported. The retry reposts the stale row version retained in ModelState, so saving again repeats the conflict. | `Controllers/DepartmentsController.cs:96-132`, `Views/Departments/Edit.cshtml:17-19` | High |
| BR-08 | Deleting an instructor clears the administrator on the single matching department before saving; the lookup throws if multiple departments match. | `Controllers/InstructorsController.cs:224-244` | High |
| BR-09 | Entity changes attempt to send create/update/delete notifications after saving; send failures are logged and do not undo the saved operation. | `Controllers/StudentsController.cs:109-118,163-172,201-213`, `Controllers/BaseController.cs:24-35`, `Services/NotificationService.cs:39-67` | High |
| BR-10 | Notifications are removed from the queue when received; a poll returns at most 10, and marking one read does not persist read state. | `Services/NotificationService.cs:70-94`, `Controllers/NotificationsController.cs:13-28,43-57` | High |

## Behaviors to preserve

These are source-derived characterization targets; they have not been verified at runtime, and no automated tests currently exist.

| ID | Observable input → expected outcome | Evidence |
|---|---|---|
| BH-01 | Open Students with no filter → first page has at most 10 students ordered by last name ascending. | `Controllers/StudentsController.cs:32-59` |
| BH-02 | Search for a first- or last-name substring while on a later page → matching results start at page 1; paging retains the current filter. | `Controllers/StudentsController.cs:21-38`, `Views/Students/Index.cshtml:64-79` |
| BH-03 | Choose name descending, date ascending or date descending → students are ordered accordingly. | `Controllers/StudentsController.cs:41-54` |
| BH-04 | Open a student with enrollments → details show course titles and grades; a student without enrollments sees the empty message. | `Controllers/StudentsController.cs:63-77`, `Views/Students/Details.cshtml:31-57` |
| BH-05 | Open student creation → enrollment date is today; submit an invalid or out-of-range date → the form shows validation errors instead of saving. | `Controllers/StudentsController.cs:81-109,147-163` |
| BH-06 | Submit valid student create, edit or delete → change is saved and the user is redirected to the student index. | `Controllers/StudentsController.cs:109-118,163-172,201-213` |
| BH-07 | Open courses → each course shows its department and image, or the no-image indication. | `Controllers/CoursesController.cs:16-20`, `Views/Courses/Index.cshtml:13-55` |
| BH-08 | With otherwise valid form data and a request within the 10 MiB request limit, submit a nonempty image with a non-allowed extension or size over 5 MiB → the course form returns with an image validation error; allowed extensions at or below 5 MiB pass these checks. A request over 10 MiB is rejected before controller validation; the limit applies to the whole request, including multipart overhead. | `Controllers/CoursesController.cs:47-70,130-153`, `Web.config:31,38` |
| BH-09 | Save a valid course with a nonempty image → a uniquely named local file is saved and its path stored with the course; replacing the image deletes the previous file if present. | `Controllers/CoursesController.cs:73-103,156-195` |
| BH-10 | Delete a course with an image → the application attempts file removal and deletes the course even if file removal throws. | `Controllers/CoursesController.cs:221-249` |
| BH-11 | Select an instructor, then one of their courses on a fresh request → instructor index shows assigned courses but omits the enrollment section: enrollments are not included in the query and lazy loading is not enabled. | `Controllers/InstructorsController.cs:16-40`, `Data/SchoolContextFactory.cs:8-14`, `Models/Course.cs:24-26`, `Views/Instructors/Index.cshtml:70-106` |
| BH-12 | Delete an instructor who administers exactly one department → that department's administrator is cleared. | `Controllers/InstructorsController.cs:224-244` |
| BH-13 | Submit a department edit after another user changes the record → conflict information and a retry prompt are displayed instead of silently overwriting the changed data. Save again without refreshing → the stale row version retained in ModelState is reposted and the conflict repeats. | `Controllers/DepartmentsController.cs:81-132`, `Views/Departments/Edit.cshtml:17-19` |
| BH-14 | Open About with students enrolled on the same date → the statistics show that date and its student count. | `Controllers/HomeController.cs:16-26`, `Views/Home/About.cshtml:9-23` |
| BH-15 | Successfully create, update or delete a student, course, instructor or department → the application attempts to enqueue an entity operation notification; an enqueue failure does not roll back the saved change. | `Controllers/StudentsController.cs:109-118,163-172,201-213`, `Controllers/CoursesController.cs:98-104,191-197,246-249`, `Controllers/InstructorsController.cs:81-87,161-164,244-247`, `Controllers/DepartmentsController.cs:47-53,85-91,156-162`, `Services/NotificationService.cs:39-67` |
| BH-16 | Poll notifications with more than 10 messages → at most 10 are returned and removed from the shared queue; a subsequent poll can receive remaining messages. | `Services/NotificationService.cs:70-76`, `Controllers/NotificationsController.cs:13-28` |
| BH-17 | Call mark-as-read → the endpoint reports success, but the service does not store a read-state change. | `Controllers/NotificationsController.cs:43-57`, `Services/NotificationService.cs:90-94` |
| BH-18 | Submit a valid course or department creation, edit or deletion → the change is saved and the user is redirected to its index. | `Controllers/CoursesController.cs:98-104,191-197,246-251`, `Controllers/DepartmentsController.cs:47-55,85-93,154-164` |
| BH-19 | Enter a course credit value outside 0–5, a supplied course title outside 3–50 characters, or a supplied department name outside 3–50 characters → model validation rejects the submission. | `Models/Course.cs:13-17`, `Models/Department.cs:12-13`, `Controllers/CoursesController.cs:47-49,130-132`, `Controllers/DepartmentsController.cs:40-47,81-85` |
| BH-20 | Delete an instructor assigned as administrator to multiple departments → the single-result lookup throws rather than clearing all departments. | `Controllers/InstructorsController.cs:229-244` |

## Build and run facts

Observed on Windows on 2026-12-14, from the repository root:

| Command | Result |
|---|---|
| `nuget restore ContosoUniversity.sln` | **Pass**, exit 0; 45 packages installed. Warning: `NU1903: Package 'Microsoft.Data.SqlClient' 2.1.4 has a known high severity vulnerability`, [GHSA-98g6-xh36-x2p7](https://github.com/advisories/GHSA-98g6-xh36-x2p7). |
| `msbuild ContosoUniversity.sln /p:Configuration=Release` | **Pass**, exit 0, using Visual Studio MSBuild 18.12.3 via its installed absolute path; output `bin/ContosoUniversity.dll`. Minimal-verbosity output contained no warnings. |
| Automated tests | No test command is specified in the legacy app profile and the solution lists one application project, not a test project (`ContosoUniversity.sln:5-6`); **0 tests run**, so behavior is not yet verified by automated tests. `SETUP_TESTING_GUIDE.md` describes manual setup. |

Startup registers MVC and calls `DbInitializer.Initialize`, which invokes `EnsureCreated` and seeds when no students exist (`Global.asax.cs:14-34`, `Data/DbInitializer.cs:10-16`). The application was not run interactively; LocalDB, MSMQ, IIS Express and filesystem permissions therefore remain runtime prerequisites to verify (`README.md`, `NOTIFICATION_SYSTEM_README.md:43-56`, `TEACHING_MATERIAL_UPLOAD.md:41-64`).

Independent [validation of source `fdcbcf1`](https://github.com/HVA-NextGen/app-contoso-university/pull/22) also passed restore and build but discovered and executed 0 tests; it reported **FAIL** because BH-01–BH-20 were not verified at runtime.

## Risks and unknowns

| Risk / unknown | Suggested question or owner | Evidence |
|---|---|---|
| The project targets .NET Framework 4.8, while the README says 4.8.2. | Build owner: which framework and deployed runtime are authoritative? | `ContosoUniversity.csproj:16`, `README.md:1-9` |
| The global authorization filter is commented out and the inspected actions have no authorization attributes; IIS Express settings alone do not prove production access control. Existing notes describe role restrictions. | Security owner: what authentication and authorization are enforced in each deployment? | `App_Start/FilterConfig.cs:8-12`, `Controllers/CoursesController.cs:13-16,44-47`, `Controllers/NotificationsController.cs:9-13`, `TEACHING_MATERIAL_UPLOAD.md:92-99`, `ContosoUniversity.csproj:21-22` |
| New MSMQ queues grant everyone full control; destructive shared polling means one browser can consume messages before another. Queue initialization happens during controller construction, outside the send-error handler. | Operations/security owner: who needs queue access and should messages be broadcast or durable per user? | `Services/NotificationService.cs:14-29,70-76`, `Controllers/BaseController.cs:10-16,24-35` |
| Upload validation trusts the extension; edit binds an image path from the request and maps it for deletion. File replacement occurs before the database save, so failures can leave files and records inconsistent. | Security/storage owner: what content validation, path ownership, access control and recovery are required? | `Controllers/CoursesController.cs:130-153,165-192` |
| Startup creates the database if absent and seeds data if no students exist; production database lifecycle and seed policy are unknown. | Data owner: should initialization run in each environment, and how are schema changes managed? | `Global.asax.cs:21-34`, `Data/DbInitializer.cs:10-16` |
| Instructor deletion assumes at most one administered department, although the model does not express that restriction. | Data owner: can one instructor administer multiple departments, and what should deletion do? | `Models/Department.cs:24-30`, `Controllers/InstructorsController.cs:229-244` |
| The checked-in `DefaultConnection` uses integrated security, not an embedded password; environment-specific connection settings have not been audited. | Operations/security owner: inventory deployment configuration and secret stores without copying credentials. | `Web.config:10-12` |
| Existing dependency advisory and absent automated tests increase upgrade risk. | Dependency and QA owners: assess the SQL client advisory and add characterization coverage before changes. | `packages.config`, restore result and BH targets above |

## Modernization hotspots

| Hotspot | Evidence / action for later planning |
|---|---|
| .NET Framework 4.8, ASP.NET MVC 5 and `System.Web` | Windows-bound legacy stack; plan a supported ASP.NET Core migration (`ContosoUniversity.csproj:16,53-65,81-83`). |
| SQL Server LocalDB | Local Windows database and integrated identity need a deployment and data-migration decision (`Web.config:10-12`, `Data/SchoolContextFactory.cs:8-14`). |
| MSMQ / `System.Messaging` | Windows-only queue, permissive creation ACL and destructive polling require explicit replacement semantics (`ContosoUniversity.csproj:65`, `Services/NotificationService.cs:14-29,70-94`). |
| IIS Express and Windows authentication | Development hosting differs from the intended modern host; verify deployed identity and authorization separately (`ContosoUniversity.csproj:18-22`, `App_Start/FilterConfig.cs:8-12`). |
| Local image storage | Files are written under the application and require writable storage, backup and content/path validation (`Controllers/CoursesController.cs:73-88,130-185`, `TEACHING_MATERIAL_UPLOAD.md:41-64`). |
| Configuration and credentials | No password is present in the checked-in `DefaultConnection`; deployment configuration remains an unknown to audit. Avoid copying any credential values (`Web.config:10-12`). |
| Package lifecycle and missing tests | EF Core 3.1 and the vulnerable SQL client require review; no test project is in the solution (`packages.config`, `ContosoUniversity.sln:5-6`, restore result above). |
