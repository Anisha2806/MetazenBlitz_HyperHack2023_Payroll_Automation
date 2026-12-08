from pathlib import Path
import pypandoc

content = r"""# MetazenBlitz HyperHack 2023 — Payroll Automation

A UiPath-based payroll automation project developed for **HyperHack 2023**. It manages employee records, attendance, salary calculations, pending payments, and salary disbursement through UiPath workflows and external JSON-based HTTP services.

> **Repository status:** This is a UiPath Studio prototype. External HTTP endpoints and machine-specific Windows paths must be configured before use.

## Table of Contents

- [What This Project Does](#what-this-project-does)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Data Model](#data-model)
- [Salary Calculation](#salary-calculation)
- [Technology Stack](#technology-stack)
- [Requirements](#requirements)
- [Installation and Setup](#installation-and-setup)
- [Running the Automation](#running-the-automation)
- [Configuration](#configuration)
- [Known Limitations](#known-limitations)
- [Security Considerations](#security-considerations)
- [Contributing](#contributing)
- [License](#license)

## What This Project Does

The project provides attended payroll workflows for:

- Administrator credential retrieval
- Employee login handling
- Adding employee records
- Viewing employee information
- Deleting employees
- Updating attendance
- Calculating monthly salaries
- Tracking pending salary
- Recording salary disbursement
- Displaying salary summaries

The workflows communicate with external data services using UiPath HTTP activities. User input is collected through dialog boxes and API responses are processed as JSON.

## How It Works

The repository is divided into independent UiPath processes.

### Authentication

`loginAdmin` retrieves administrator username and password values from an external service.

`EMP Login Payroll Automation` retrieves employee username data, removes enclosing quotation marks from the HTTP response, and combines the username with the employee ID.

### Employee Management

`AddEmployee` collects:

- Employee name
- Employee ID
- Department
- Position
- Joining date
- Attendance
- Casual leave
- Increment
- Salary
- Provident fund percentage
- Working days
- Pending salary

The collected values are submitted through HTTP requests.

`GetEmployeeDetails` retrieves a JSON employee record using the employee ID and extracts its fields for use by other workflows.

`DeleteEmployee` sends a delete request and determines whether the employee was removed successfully.

### Attendance

`AttendanceDetails`:

1. Retrieves the employee's current attendance.
2. Converts it to an integer.
3. Adds one.
4. Sends the updated value to the external service.

### Payroll Calculation

`EmployeeSalary` retrieves the employee's:

- Attendance
- Casual leave
- Monthly salary
- Provident fund percentage
- Working days

It then calculates unpaid leave days and PF deductions.

```text
Daily salary = Monthly salary / Number of working days
Leave days = Working days - Attendance
Additional unpaid leave = Leave days - Casual leave
```

If additional unpaid leave exists:

```text
Adjusted salary = Salary - (Additional unpaid leave × Daily salary)
Final salary = Adjusted salary - (PF percentage × Adjusted salary)
```

Otherwise:

```text
Final salary = Salary - (PF percentage × Salary)
```

The final result is saved as `MonthlySalary`.

### Salary Disbursement

`SendingSalary`:

1. Combines the pending salary and monthly salary.
2. Subtracts the salary sent to the employee.
3. Updates the pending salary.
4. Updates or resets the `SentSalary` value.

`Salarypage` calculates the total salary by combining monthly salary and pending salary.

## Project Structure

```text
.
├── AddEmployee/
│   ├── AddEmployee.xaml
│   ├── Main.xaml
│   └── project.json
├── AttendanceDetails/
│   ├── Main.xaml
│   └── project.json
├── DeleteEmployee/
│   ├── DeleteEmployee.xaml
│   ├── Main.xaml
│   └── project.json
├── EMP Login Payroll Automation/
│   ├── Main.xaml
│   └── project.json
├── EmployeeSalary/
│   ├── EmployeeSalary.xaml
│   ├── Main.xaml
│   └── project.json
├── GetEmployeeDetails/
│   ├── GetEmployeeDetails.xaml
│   ├── Main.xaml
│   └── project.json
├── loginAdmin/
│   ├── GetAdminCredentials.xaml
│   └── project.json
├── Salarypage/
│   ├── salary.xaml
│   ├── Main.xaml
│   └── project.json
├── SendingSalary/
│   ├── salary.xaml
│   ├── Main.xaml
│   └── project.json
├── Payroll Automation.uiapp
└── README.md
```

## Data Model

The workflows expect JSON employee records containing fields similar to:

| **Field** | **Purpose** |
| :--- | :--- |
| `EMP NAME` | Employee name |
| `Attendance` | Number of attended days |
| `CL` | Casual leave allowance |
| `Dep` | Department |
| `Increment` | Increment or raise information |
| `Joining date` | Employee joining date |
| `No of working days` | Working days in the payroll period |
| `PF` | Provident fund percentage |
| `Pending salary for staffs` | Previously unpaid salary |
| `Position` | Employee position |
| `Salary` | Base monthly salary |
| `MonthlySalary` | Calculated salary |
| `SentSalary` | Amount already paid |

Exact endpoint behavior depends on the external service used by the workflows.

## Salary Calculation

The salary workflow performs the following operations:

```text
Working days:        30
Attendance:          28
Casual leave:        2
Base salary:         30000
PF percentage:       10
```

```text
Daily salary            = 30000 / 30 = 1000
Leave days              = 30 - 28 = 2
Additional unpaid leave = 2 - 2 = 0
Final salary            = 30000 - (30000 × 10%)
                        = 27000
```

If leave days exceed casual leave, the additional leave days reduce the employee's salary before PF is applied.

## Technology Stack

- UiPath Studio 23.6.1
- Windows target framework
- Visual Basic expressions
- UiPath HTTP/WebAPI activities
- Newtonsoft.Json
- UiPath Excel activities
- UiPath Mail activities
- UiPath UI Automation
- UiPath Python activities
- UiPath System and Testing activities

The repository does not contain a standalone backend or database. It depends on external APIs and UiPath services.

## Requirements

- Windows operating system
- UiPath Studio 23.6 or a compatible version
- Network access to the configured HTTP endpoints
- Required UiPath packages from `project.json`
- Access to the external employee data service
- Valid employee and payroll data

## Installation and Setup

Clone the repository:

```bash
git clone https://github.com/Anisha2806/MetazenBlitz_HyperHack2023_Payroll_Automation.git
cd MetazenBlitz_HyperHack2023_Payroll_Automation
```

Then:

1. Open UiPath Studio.
2. Open an individual process folder or the `Payroll Automation.uiapp` package.
3. Allow UiPath to restore the package dependencies.
4. Review all HTTP activities and replace prototype endpoints.
5. Replace hard-coded Windows file paths.
6. Configure credentials and API authentication.
7. Verify that the backend JSON field names match the workflow expressions.
8. Test each workflow before production use.

## Running the Automation

Run the workflow required for the operation:

- `AddEmployee` — add an employee
- `loginAdmin` — retrieve administrator credentials
- `EMP Login Payroll Automation` — process employee login
- `GetEmployeeDetails` — retrieve employee payroll data
- `AttendanceDetails` — update attendance
- `EmployeeSalary` — calculate monthly salary
- `SendingSalary` — process a salary payment
- `DeleteEmployee` — delete an employee
- `Salarypage` — calculate total salary

## Configuration

Before running the project:

- Replace hard-coded URLs in HTTP activities.
- Replace the `defaultempdata.txt` Windows path.
- Move credentials to UiPath Orchestrator assets or environment secrets.
- Configure the external employee API.
- Verify HTTP methods and JSON payload structures.
- Validate integer and salary inputs.
- Test success and failure responses.
- Use HTTPS endpoints for payroll data.

## Known Limitations

- No license is included.
- Several workflows contain local Windows file paths.
- API endpoint details are embedded in the workflows.
- Credentials may not be securely configured.
- The salary calculation uses integer conversion and may not be suitable for decimal currencies.
- Delete success is inferred from response values rather than a documented API contract.
- Error handling is incomplete.
- There are no automated tests or test datasets.
- The project uses duplicated logic instead of reusable UiPath libraries.
- HTTP failures and malformed JSON are not handled consistently.
- The repository's backend service is not included.

## Security Considerations

- Do not commit real passwords or API keys.
- Store secrets in UiPath Orchestrator or another secret manager.
- Authenticate every API request.
- Use HTTPS instead of HTTP.
- Restrict access to payroll and employee deletion operations.
- Maintain audit logs for attendance, salary, and deletion changes.
- Avoid storing employee payroll data in unprotected local text files.

## Contributing

Contributions can focus on:

- Centralizing endpoint configuration
- Adding secure credential storage
- Removing machine-specific paths
- Creating reusable UiPath workflows
- Adding logging and exception handling
- Implementing automated tests
- Validating payroll input
- Supporting decimal currency calculations
- Documenting the API contract
- Splitting duplicate modules into reusable components
"""

output_path = "/mnt/data/README.md"
pypandoc.convert_text(content, "md", format="md", outputfile=output_path, extra_args=["--standalone"])
print(f"Created: {output_path}")
