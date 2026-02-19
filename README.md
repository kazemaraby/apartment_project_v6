# 🏢 Apartment Selection System

A Django web application that allows residents to **manually select their own apartment** through a guided 3-step flow, with time-window access control, admin reports, and Excel-based data management.

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [Default Accounts](#-default-accounts)
- [User Flow](#-user-flow)
- [Admin Tools](#-admin-tools)
- [Excel Import & Export](#-excel-import--export)
- [Data Models](#-data-models)
- [URL Reference](#-url-reference)
- [Business Rules](#-business-rules)

---

## ✨ Features

### For Users
- **3-step apartment selection**: Building → Floor → Apartment
- **Time-window access control**: each user can only access the system during their assigned time slot
- **Live countdown timer**: shows days/hours/minutes/seconds until their slot opens, auto-refreshes when it does
- **Personal selection page**: view or cancel their confirmed apartment at any time
- **Clean UI**: fully booked buildings and floors are hidden automatically — no "Taken" clutter

### For Admins
- **Excel import** for Buildings, Floors, Apartments, and Users (with downloadable templates)
- **CSV upload** to assign time windows to users in bulk
- **3 detailed reports** exportable to Excel
- **Django Admin panel** with full data management
- **Staff accounts bypass** the time-window restriction entirely

---

## 🛠 Tech Stack

| Component | Technology |
|-----------|------------|
| Backend   | Python 3.10+ / Django 4.x+ |
| Database  | SQLite (default, swap to PostgreSQL for production) |
| Excel I/O | `openpyxl` |
| Frontend  | Pure HTML/CSS (no external frameworks) |
| Auth      | Django built-in authentication |

---

## 📁 Project Structure

```
apartment_project/
│
├── manage.py
├── seed_data.py                  ← populate sample data
├── sample_windows.csv            ← example CSV for access window upload
├── README.md
│
├── apartment_project/            ← Django project config
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
└── apartments/                   ← Main application
    ├── models.py                 ← All database models
    ├── views.py                  ← All views (selection flow + admin tools)
    ├── urls.py                   ← URL routing
    ├── admin.py                  ← Django admin configuration
    └── templates/apartments/
        ├── base.html             ← Shared layout & nav
        ├── login.html
        ├── access_denied.html    ← Countdown / expired slot page
        │
        ├── step1_building.html   ← Selection Step 1
        ├── step2_floor.html      ← Selection Step 2
        ├── step3_apartment.html  ← Selection Step 3
        ├── confirm_selection.html
        ├── my_selection.html
        ├── cancel_selection.html
        │
        ├── import_hub.html       ← Import landing page
        ├── import_page.html      ← Reusable import UI (all 4 importers)
        ├── upload_windows.html   ← CSV window upload
        ├── list_windows.html     ← All access windows table
        │
        ├── assignment_report.html
        ├── unselected_users_report.html
        └── timeframe_report.html
```

---

## ⚙️ Installation

### 1. Clone / extract the project

```bash
cd apartment_project
```

### 2. Create a virtual environment

```bash
python -m venv env
source env/bin/activate        # Linux / macOS
env\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install django openpyxl
```

### 4. Apply database migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. (Optional) Load sample data

```bash
python seed_data.py
```

This creates two sample buildings (Tower A & Tower B), 5 floors each, 4 apartments per floor, one superuser, and four regular users.

### 6. Start the development server

```bash
python manage.py runserver
```

Open → **http://127.0.0.1:8000/**

---

## 🚀 Quick Start

```bash
python -m venv env && source env/bin/activate
pip install django openpyxl
python manage.py makemigrations && python manage.py migrate
python seed_data.py
python manage.py runserver
```

---

## 👥 Default Accounts

After running `seed_data.py`:

| Username | Password  | Role       |
|----------|-----------|------------|
| `admin`  | `admin123`| Superuser — full access, no time window needed |
| `mohsen` | `pass123` | Regular user |
| `ahmed`  | `pass123` | Regular user |
| `sara`   | `pass123` | Regular user |
| `khalid` | `pass123` | Regular user |

> **Note:** Regular users cannot access the selection system until an admin assigns them a time window.

---

## 🧭 User Flow

```
Login
  │
  ├─ No time window assigned?  → "Contact administrator" page
  │
  ├─ Window upcoming?          → Live countdown timer (auto-refreshes when slot opens)
  │
  ├─ Window expired?           → "Your slot has passed" page
  │
  └─ Window active?
       │
       ├─ Step 1: Choose Building   (fully reserved buildings are hidden)
       ├─ Step 2: Choose Floor      (fully reserved floors are hidden)
       ├─ Step 3: Choose Apartment  (taken apartments are hidden)
       ├─ Confirm Selection         (add optional notes)
       └─ ✅ My Selection           (view or cancel anytime)
```

---

## 🛠 Admin Tools

All admin tools are accessible from the top navigation bar when logged in as staff.

### ⚙️ Upload Access Windows
**URL:** `/admin-tools/upload-windows/`

Upload a CSV file to assign time slots to users in bulk.

**CSV format:**
```
username,start_time,end_time
mohsen,2026-02-17 09:00,2026-02-17 09:30
ahmed,2026-02-17 09:30,2026-02-17 10:00
sara,2026-02-17 10:00,2026-02-17 10:30
khalid,2026-02-17 10:30,2026-02-17 11:00
```
- Datetime format: `YYYY-MM-DD HH:MM` (all times UTC)
- Re-uploading a user **updates** their existing window
- A ready-to-use `sample_windows.csv` is included in the project

---

### 📊 Reports

#### Assignment Report — `/admin-tools/report/`
Full overview with three sections:
- ✅ **Assigned apartments** — who selected which unit, when, with notes
- ⏳ **Users without a selection** — their window status and action needed
- 🔓 **Available apartments** — every unit still free

Supports filtering by **building** and by **status**. Exports a 3-sheet Excel file.

#### Unselected Users Report — `/admin-tools/report/unselected/`
Dedicated view of all users who **have not selected** an apartment yet.
- Clickable summary cards filter the table instantly (Active / Upcoming / Expired / No Window)
- Shows what action is needed for each user
- Excel export

#### Timeframe Report — `/admin-tools/report/timeframe/`
Every user side-by-side with their time slot and selection result.
- Filter by window status
- Sort by slot time, username, or status
- Row highlights: green = confirmed, yellow = window currently active
- Excel export

---

## 📥 Excel Import & Export

### Import Hub — `/admin-tools/import/`

Four importers, each with:
1. **Download Template** button → formatted `.xlsx` with correct headers, example rows, and usage notes
2. **Upload file** → drag-and-drop or click to browse
3. **Row-by-row results** → shows created/updated/error for each row
4. Existing records are **updated** on re-import; new records are **created**

| Importer | URL | Required Columns |
|----------|-----|-----------------|
| 🏢 Buildings  | `/admin-tools/import/buildings/`  | `building_name`, `address`, `total_floors`, `description` |
| 🏗️ Floors     | `/admin-tools/import/floors/`     | `building_name`, `floor_number`, `floor_label` |
| 🏠 Apartments | `/admin-tools/import/apartments/` | `building_name`, `floor_number`, `apartment_number`, `rooms`, `size_sqm`, `description` |
| 👥 Users      | `/admin-tools/import/users/`      | `username`, `password`, `first_name`, `last_name`, `email`, `national_id`, `mobile` |

> **Recommended setup order:** Buildings → Floors → Apartments → Users → Upload Windows

### Excel Exports

All three reports have an **⬇️ Export Excel** button that produces a styled `.xlsx` file with:
- Dark blue header row with white bold text
- Alternating row colours
- Frozen header row
- Auto-sized columns
- All data including **National ID** and **Mobile** fields

---

## 🗄 Data Models

```
User (Django built-in)
 ├── UserProfile          national_id, mobile
 ├── UserAccessWindow     start_time, end_time
 └── ApartmentSelection   → Apartment, selected_at, notes

Building
 └── Floor
      └── Apartment
           └── ApartmentSelection
```

| Model | Key Fields |
|-------|-----------|
| `UserProfile` | `user` (OneToOne), `national_id`, `mobile` |
| `UserAccessWindow` | `user` (OneToOne), `start_time`, `end_time` |
| `Building` | `name` (unique), `address`, `total_floors`, `description` |
| `Floor` | `building` (FK), `number`, `label` |
| `Apartment` | `floor` (FK), `number`, `rooms`, `size_sqm`, `description`, `is_available` |
| `ApartmentSelection` | `user` (OneToOne), `apartment` (OneToOne), `selected_at`, `notes` |

`UserProfile` is **auto-created** via a Django signal every time a new `User` is saved.

---

## 🔗 URL Reference

| URL | View | Description |
|-----|------|-------------|
| `/` | `select_building` | Step 1 — choose a building |
| `/building/<id>/floors/` | `select_floor` | Step 2 — choose a floor |
| `/building/<id>/floor/<id>/apartments/` | `select_apartment` | Step 3 — choose an apartment |
| `/confirm/<id>/` | `confirm_selection` | Confirm and submit selection |
| `/my-selection/` | `my_selection` | View current selection |
| `/cancel/` | `cancel_selection` | Cancel current selection |
| `/login/` | Django built-in | Login page |
| `/logout/` | Django built-in | Logout |
| `/admin/` | Django Admin | Full admin panel |
| `/admin-tools/upload-windows/` | `upload_windows_csv` | Upload access window CSV |
| `/admin-tools/list-windows/` | `list_windows` | View all access windows |
| `/admin-tools/report/` | `assignment_report` | Full assignment report |
| `/admin-tools/report/unselected/` | `unselected_users_report` | Users without selection |
| `/admin-tools/report/timeframe/` | `timeframe_report` | All users + timeframes |
| `/admin-tools/import/` | `import_hub` | Import hub landing page |
| `/admin-tools/import/buildings/` | `import_buildings` | Import buildings from Excel |
| `/admin-tools/import/floors/` | `import_floors` | Import floors from Excel |
| `/admin-tools/import/apartments/` | `import_apartments` | Import apartments from Excel |
| `/admin-tools/import/users/` | `import_users` | Import users from Excel |

---

## 📐 Business Rules

- Each user can select **only one apartment**
- Each apartment can be selected by **only one user**
- Selection is only possible **during the user's assigned time window**
- **Staff and superuser accounts** bypass the time window entirely
- Once an apartment is selected, it is **hidden** from all other users
- Buildings and floors with **no available apartments** are hidden from the selection flow
- Users can **cancel** their selection (within their active window) to free the apartment and pick again
- Cancelled apartments immediately become available for others
- All datetimes are stored and displayed in **UTC**

---

## 🔒 Production Checklist

Before going live, update `apartment_project/settings.py`:

```python
SECRET_KEY = 'your-real-secret-key-here'   # change this!
DEBUG = False
ALLOWED_HOSTS = ['yourdomain.com']

# Switch to PostgreSQL
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'apartment_db',
        'USER': 'db_user',
        'PASSWORD': 'db_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

Also run:
```bash
python manage.py collectstatic
```
