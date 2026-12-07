# Employee Salary Slip Automation System

> Built for Nippon Toyota | Internship Task 1 Submission

An automated payroll system that generates professional PDF salary slips and emails them directly to employees — built with Python Flask.

---

## Live Demo

- **App URL:** https://salary-slip-automation-system.onrender.com
- **Admin Username:** `admin`
- **Admin access:** Use the demo password shared by the project maintainer.

- Render's free web service may take about a minute to wake after inactivity.
- The live demo uses **Supabase PostgreSQL** and **Gmail API**. Use fictional payroll data and a mailbox you control when testing email delivery.

---

## Task Overview

This project fulfills **Task 1: Employee Salary Slip Automation System**, which requires:

- Admin portal to upload employee and payroll data
- Dynamic PDF salary slip generation
- Automated email dispatch to each employee
- **Bonus:** Password-protected PDFs

---

## Features Implemented

### Core Features

- Admin login with session-based authentication
- Upload employee master data via CSV or Excel
- Upload monthly salary sheet via CSV or Excel
- Preview uploaded salary data before processing
- Dynamic PDF salary slip generation using ReportLab
- Net salary auto-calculation: `(Base Salary + HRA + Allowances) - Deductions`
- Automated email dispatch with a PDF attachment via Gmail API in the live demo
- Professional HTML email template with employee name and payment month

### Bonus Feature

- Password-protected PDF salary slips
- PDF password uses the first four characters of the name after spaces are removed, in lowercase, followed by birth day and month (`DDMM`). If the date of birth is unavailable, it uses the employee ID.
- Example: Arjun Menon born 15th June → password is `arju1506`
- The email provides instructions for opening the PDF.

### Additional Features (Beyond Requirements)

- Employee management: view, edit, and delete employees without linked salary records
- Salary records management: view, edit, delete records
- Email dispatch logs with timestamps and status
- Selective sending: choose specific employees via checkboxes
- Duplicate prevention: upsert logic on re-upload
- Download sample Excel files directly from the app
- Dashboard with live statistics
- Mobile-responsive admin UI with collapsible navigation
- Supabase PostgreSQL for persistent demo data (SQLite by default for local development)
- Bulk slip dispatch UX: one batch summary after all employees finish (progress bar while processing)
- Inline empty states on list pages with call-to-action buttons (no toast spam on first login)
- Employee selections are deduplicated within a request. Sending again can create a new dispatch.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Python 3, Flask |
| Database | PostgreSQL (production) / SQLite (local dev) with SQLAlchemy ORM |
| PDF Generation | ReportLab |
| PDF Encryption | pikepdf |
| Email | Gmail API with OAuth 2.0 in the live demo. Resend and SendGrid are supported as alternatives. |
| File Parsing | Pandas, openpyxl |
| Frontend | HTML, CSS, Vanilla JavaScript |
| Deployment | Render.com |
| Database driver | psycopg2-binary (PostgreSQL) |
| Environment | python-dotenv |

---

## Database Schema

### Employee Table

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| employee_id | String | Unique employee identifier |
| name | String | Full name |
| email | String | Email address |
| designation | String | Job title |
| date_of_birth | Date | Date of birth (stored as DATE; shown as DD-MM-YYYY) |
| created_at | DateTime | Record created timestamp |
| updated_at | DateTime | Last updated timestamp |

### SalaryRecord Table

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| employee_id | String | Foreign key to Employee |
| base_salary | Float | Basic salary |
| hra | Float | House rent allowance |
| allowances | Float | Other allowances |
| deductions | Float | Total deductions |
| net_salary | Float | Calculated net pay |
| month | String | Pay month |
| year | Integer | Pay year |

### EmailLog Table

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| employee_id | String | Employee reference |
| employee_name | String | Name at time of sending |
| month | String | Pay period month |
| year | Integer | Pay period year |
| sent_at | DateTime | Timestamp of send |
| status | String | `success` or `failed` |

### UploadLog Table

| Column | Type | Description |
|--------|------|-------------|
| id | Integer | Primary key |
| upload_type | String | `employees` or `salary` |
| file_name | String | Uploaded file name |
| records_added | Integer | New records count |
| records_updated | Integer | Updated records count |
| uploaded_at | DateTime | Upload timestamp |

---

## Project Structure

```
salary-slip-automation-system/
├── app.py                  # Main Flask app, all routes
├── config.py               # Configuration settings
├── models.py               # SQLAlchemy database models
├── requirements.txt        # Python dependencies
├── gunicorn.conf.py        # Production server config
├── Procfile                # Render start command
├── render.yaml             # Render deployment blueprint
├── .env.example            # Environment variable template
├── templates/
│   ├── base.html           # Base layout with sidebar
│   ├── login.html          # Admin login page
│   ├── dashboard.html      # Main dashboard
│   ├── upload_employees.html
│   ├── upload_salary.html
│   ├── preview.html        # Salary preview + batch send (summary UI)
│   ├── partials/
│   │   └── empty_state.html  # Reusable inline empty-state card
│   ├── employees.html      # Employee management
│   ├── edit_employee.html
│   ├── salary_records.html
│   ├── edit_salary.html
│   └── email_logs.html
├── utils/
│   ├── pdf_generator.py    # ReportLab PDF + pikepdf encryption
│   ├── email_sender.py       # Gmail, Resend, and SendGrid transports
│   ├── csv_parser.py         # Pandas file parsing
│   ├── dob_util.py           # Date of birth parsing & validation
│   ├── sample_templates.py   # Dynamic Excel sample downloads
│   ├── slip_service.py       # PDF + email orchestration
│   ├── auth.py               # Admin authentication
│   ├── db_migrate.py         # Schema upgrades (SQLite + PostgreSQL)
│   ├── ui_helpers.py         # Flash filtering (empty states vs actions)
│   ├── paths.py              # Upload/PDF path helpers
│   └── logging_config.py     # Logging setup
├── uploads/                # Temporary uploaded files
└── generated_pdfs/         # Generated salary slip PDFs
```

Sample Excel templates are generated on demand via `/download/sample-employees` and `/download/sample-salary` (no static files required).

---

## How to Test the Live App

### Step 1 — Login

1. Go to [https://salary-slip-automation-system.onrender.com](https://salary-slip-automation-system.onrender.com)
2. Sign in as `admin` with the demo password shared by the project maintainer.

### Step 2 — Upload Employees

1. Go to **Upload Employees**
2. Click **Download Sample Employee Sheet** or use your own file
3. Required columns: `Employee ID`, `Name`, `Email`, `Designation`
4. **Date of Birth** is optional. Use an Excel date cell or text in `DD-MM-YYYY` or `YYYY-MM-DD` format.
5. Upload the file and confirm success on the dashboard

### Step 3 — Upload Salary Sheet

1. Go to **Upload Salary**
2. Click **Download Sample Salary Sheet** or use your own file
3. Required columns: `Employee ID`, `Base Salary`, `HRA`, `Allowances`, `Deductions`, `Month`, `Year`
4. Employee IDs must already exist in the employee master
5. Upload the file — you will be redirected to the preview page

### Step 4 — Generate & Send

1. On the **Preview** page, select specific employees or **Select All**
2. Click **Generate & Send** — the button disables and a **progress bar** runs while each employee is processed (one request per employee on Render free tier)
3. When finished, a **single summary card** appears, for example:

   **Salary Slip Generation Completed**  
   Total Processed: 4 · Successfully Sent: 4 · Failed: 0

4. The app sends each password-protected PDF to the email saved on the employee record.

> **Tip:** Use **Email Logs** for per-employee send status and timestamps — not repeated on-screen toasts.

> **Email status:** Sent means the email provider accepted the request. It does not confirm inbox delivery.

### Step 5 — Check Email Logs

1. Go to **Email Logs** to see dispatch history and timestamps. A failed entry stays in the history after a retry.

### Deleting Employees

Employees with salary records are redirected to **Salary Records** for review. The app blocks deletion while linked salary records exist.

---

## Sample File Format

### Employee Sheet

| Employee ID | Name | Email | Designation | Date of Birth |
|-------------|------|-------|-------------|---------------|
| EMP001 | Arjun Menon | arjun@example.com | Engineer | 15-06-1995 |

### Salary Sheet

| Employee ID | Base Salary | HRA | Allowances | Deductions | Month | Year |
|-------------|-------------|-----|------------|------------|-------|------|
| EMP001 | 45000 | 18000 | 5000 | 3200 | June | 2025 |

---

## Password Protected PDFs (Bonus Feature)

Each generated salary slip is automatically password protected using **pikepdf**.

For a valid date of birth, use the first four characters of the employee's name after removing spaces and converting it to lowercase, followed by the two-digit day and month. For example, Arjun Menon, born 15 June, uses `arju1506`. When the date of birth is unavailable, the password is the employee ID and the email includes that ID.

---

## Local Setup Instructions

### Prerequisites

- Python 3.10+
- pip

### Steps

**1. Clone the repository**

```bash
git clone https://github.com/abinavdev/salary-slip-automation-system.git
cd salary-slip-automation-system
```

**2. Create virtual environment**

```bash
python -m venv venv
```

Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Mac/Linux:

```bash
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Create `.env` file**

```bash
cp .env.example .env
```

Fill in your values:

```env
SECRET_KEY=replace-with-a-random-secret
ADMIN_USERNAME=admin
ADMIN_PASSWORD=replace-with-a-local-password
FLASK_ENV=development
```

**Database (local):** Do not set `DATABASE_URL`. The app automatically creates and uses `salary_system.db` in the project folder.

**Database (optional):** To test against PostgreSQL locally, set `DATABASE_URL` to your PostgreSQL connection string in `.env`. Use the `postgresql+psycopg2://` scheme to explicitly select the driver included in `requirements.txt`.

**5. Run the app**

```bash
python app.py
```

**6. Open browser**

[http://127.0.0.1:5000](http://127.0.0.1:5000)

---

## Live Deployment and Email Setup

The Flask service runs on Render's Free plan from the `main` branch. It starts with `gunicorn app:app`. Supabase hosts the PostgreSQL database. The live service receives its connection string through `DATABASE_URL`. Uploads and generated PDFs use writable temporary storage under `INSTANCE_PATH`. The app creates missing tables at startup.

The checked-in [Render blueprint](render.yaml) describes a separate deployment with Render-managed PostgreSQL and a Gunicorn config file. The existing demo uses the settings in its Render dashboard.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Supabase PostgreSQL connection string |
| `INSTANCE_PATH` | Writable location for uploads and generated PDFs |
| `FLASK_ENV` | Set to `production` on Render |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD` | Admin sign-in |
| `SECRET_KEY` | Flask session signing |
| `GMAIL_FROM_EMAIL` | Gmail mailbox that authorized sending |
| `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET` | Google OAuth web client credentials |
| `GMAIL_REFRESH_TOKEN` | Offline refresh token authorized for the Gmail send scope |
| `FROM_EMAIL` | Optional contact and Reply-To fallback when `COMPANY_EMAIL` is unset |

### Configure Gmail Sending

1. Enable the [Gmail API](https://developers.google.com/workspace/gmail/api/guides/sending) in Google Cloud. Create a web OAuth client and authorize the sending mailbox for the scope `https://www.googleapis.com/auth/gmail.send` with offline access.
2. Add all four `GMAIL_*` variables to the Render service, or to your local `.env` for local email testing. Keep credentials in environment settings or a local untracked file.
3. After deploying, check [`/health`](https://salary-slip-automation-system.onrender.com/health) for `database: true` and `email_config: true`. That endpoint checks configuration presence. Verify actual sending with one fictional slip and a mailbox you control.

Google OAuth refresh tokens for an external app in **Testing** expire after seven days. [Google OAuth token expiration](https://developers.google.com/identity/protocols/oauth2#expiration)

When `GMAIL_FROM_EMAIL` is set, the app uses Gmail and requires the other three Gmail variables. Otherwise, it uses Resend if `RESEND_API_KEY` is set, or SendGrid if configured. These alternatives are not automatic retries after a Gmail failure.

---

## Application Screenshots

### Admin Authentication
![Admin Authentication](screenshots/admin-auth.png)

### Dashboard
![Dashboard](screenshots/dashboard.png)

### Employee Management
![Employees](screenshots/employees.png)

### Upload Employee Data
![Upload Employee Data](screenshots/upload-employee.png)

### Upload Salary Data
![Upload Salary Data](screenshots/upload-salary.png)

### Salary Records
![Salary Records](screenshots/salary-records.png)

### Email Logs
![Email Logs](screenshots/email-logs.png)

### Generated Salary Slip PDF
![Generated Salary Slip PDF](screenshots/pdf.jpeg)

### Salary Slip Email Template
![Salary Slip Email](screenshots/email.jpeg)

---

**Nippon Toyota | Internship Submission — Task 1**
