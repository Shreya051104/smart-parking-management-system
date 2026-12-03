# Smart Parking Management System (Django + MySQL)

A full-stack college project built with Python Django and MySQL. Application behavior is handled by Django views and forms; the browser UI uses server-rendered Django templates and local CSS, with no frontend JavaScript or build step.

## Features

### User
- View parking slots and their current status: Available, Occupied or Maintenance.
- Enter name and vehicle registration number.
- Select and book an available slot.
- Receive a high-entropy booking ID and confirmation page after successful booking.
- Cancel an active booking using the booking ID.
- Slot availability is updated when a booking is made or cancelled.

### Administrator
- Secure staff login using Django authentication.
- CSRF-protected sign-out and administrator-only management actions.
- Read-only built-in Django admin for parking records, preserving booking rules.
- View dashboard statistics.
- Add, view, update and delete parking slots.
- View all bookings and booking details.
- Manage slot availability.
- Prevent deleting slots with active bookings and prevent incorrectly releasing occupied slots.
- Browse booking history using pagination.

## Clone the repository

```powershell
git clone https://github.com/Shreya051104/smart-parking-management-system.git
cd smart-parking-management-system
```

## Requirements
- Python 3.10 or later
- MySQL Server 8.x
- MySQL Workbench (optional)
- VS Code (recommended)

## Setup on Windows (PowerShell)

### 1. Create and activate a virtual environment
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```
If PowerShell blocks activation, run:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

### 2. Install dependencies
```powershell
pip install -r requirements.txt
```
The project uses PyMySQL as its Django MySQL adapter, so installing `mysqlclient` or the Microsoft C++ Build Tools is not required.

### 3. Create the MySQL database
Start MySQL Server, open MySQL Workbench or the MySQL command line, and run:
```sql
CREATE DATABASE smart_parking CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'smart_parking_app'@'127.0.0.1' IDENTIFIED BY 'choose-a-strong-unique-password';
GRANT ALL PRIVILEGES ON smart_parking.* TO 'smart_parking_app'@'127.0.0.1';
```

### 4. Configure environment variables
Copy the example file:
```powershell
Copy-Item .env.example .env
```
Edit `.env` and set your MySQL username and password:
```env
SECRET_KEY=replace-with-a-long-random-secret
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
CSRF_TRUSTED_ORIGINS=
DB_NAME=smart_parking
DB_USER=smart_parking_app
DB_PASSWORD=your_mysql_password
DB_HOST=127.0.0.1
DB_PORT=3306
DB_CONN_MAX_AGE=60
```
Use a MySQL user restricted to this database rather than the MySQL `root` account.

### 5. Create database tables
```powershell
python manage.py migrate
```
The project includes its migrations. Run `makemigrations` only after changing models.

### 6. Create administrator account
```powershell
python manage.py createsuperuser
```
Follow the prompts to create a username, email (optional) and password. This account can access the project admin dashboard because it is a staff superuser.

### 7. Run the project
```powershell
python manage.py runserver
```
Add parking spaces from the administrator dashboard before accepting bookings. Spaces and bookings are stored in MySQL and remain there when the web server stops.

Open:
- User website: http://127.0.0.1:8000/
- Custom admin dashboard: http://127.0.0.1:8000/admin/dashboard/
- Django built-in admin: http://127.0.0.1:8000/django-admin/
- Health check: http://127.0.0.1:8000/health/

## Run automated tests

The test settings use a temporary in-memory SQLite database, so tests do not alter real MySQL bookings:

```powershell
python manage.py test parking.tests --settings=smartparking.test_settings
```

## Deploy to Railway

The app is prepared for Railway with Gunicorn, WhiteNoise static files, secure production settings, and a database-backed `/health/` endpoint. Railway's [Django guide](https://docs.railway.com/guides/django), [MySQL guide](https://docs.railway.com/databases/mysql), and [health check guide](https://docs.railway.com/deployments/healthchecks) have current platform steps.

1. Create a Railway project and deploy this folder from your own GitHub repository or Railway CLI. `.env` is excluded by `.gitignore`; never upload it or paste its secrets into source control.
2. Add a Railway MySQL service and name it `MySQL`.
3. In the Django service's Variables, set:

   ```env
   DEBUG=False
   SECRET_KEY=<a unique random secret>
   ALLOWED_HOSTS=healthcheck.railway.app,<your-generated-domain>
   CSRF_TRUSTED_ORIGINS=https://<your-generated-domain>
   DB_NAME=${{MySQL.MYSQLDATABASE}}
   DB_USER=${{MySQL.MYSQLUSER}}
   DB_PASSWORD=${{MySQL.MYSQLPASSWORD}}
   DB_HOST=${{MySQL.MYSQLHOST}}
   DB_PORT=${{MySQL.MYSQLPORT}}
   DB_CONN_MAX_AGE=60
   ```

   Generate a secret locally with `python -c "import secrets; print(secrets.token_urlsafe(64))"`. Do not reuse the development key or put it in this repository. Replace `<your-generated-domain>` with the Railway domain after generating one; include a custom domain too if you add one.

4. Configure the Django service commands in Railway:
   - Build command: `python -m pip install -r requirements.txt && python manage.py collectstatic --noinput`
   - Pre-deploy command: `python manage.py migrate`
   - Start command: `gunicorn smartparking.wsgi:application --bind 0.0.0.0:$PORT`
   - Health check path: `/health/`
5. Generate a public domain in the service's Networking settings. Visit `/health/`; it should return `{"status": "ok"}`. Then create the administrator using the Railway service shell or CLI: `python manage.py createsuperuser`.
6. Enable database backups in Railway. Add the actual parking-space inventory through the dashboard before accepting bookings.

The local MySQL database is not automatically exposed or copied to Railway. There are currently no spaces or bookings in the local database; add actual inventory on the deployed site, or deliberately export/import records if you have data to preserve. Do not collect customer names and vehicle registrations publicly until you have an appropriate privacy notice, access controls, retention policy, and database backup plan.

## First-time use
1. Open the custom admin dashboard and sign in with the superuser account.
2. Add parking slots such as A01, A02, A03, B01.
3. Open the user website.
4. Select an available slot and submit name and vehicle registration.
5. Save the generated booking ID.
6. Cancel the booking from the home page using that booking ID.

## Project structure
```text
smart-parking-django/
├── manage.py
├── requirements.txt
├── .env.example
├── smartparking/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   ├── asgi.py
│   └── test_settings.py
├── parking/
│   ├── migrations/
│   │   ├── 0001_initial.py
│   │   └── 0002_booking_code_entropy.py
│   ├── models.py
│   ├── forms.py
│   ├── views.py
│   ├── health_urls.py
│   ├── tests.py
│   ├── urls.py
│   └── admin.py
├── Procfile
├── templates/
│   ├── base.html
│   └── parking/
│       ├── home.html
│       ├── admin_login.html
│       ├── admin_dashboard.html
│       ├── booking_confirmation.html
│       └── confirm_delete_slot.html
├── static/
│   └── css/style.css
└── database/schema.sql
```

## Main database tables
- `parking_parkingslot`: parking slot number, location, vehicle type and status.
- `parking_booking`: customer name, vehicle number, selected slot, booking ID, booking status and timestamps.
- `auth_user`: Django administrator accounts.
- `django_session`: login session data.

## Important implementation notes
- Booking uses a database transaction and row lock to avoid two concurrent users booking the same available slot.
- The slot foreign key uses `PROTECT`, so a slot with booking history cannot be deleted accidentally.
- This is a college/demo project. Before public deployment, set `DEBUG=False`, use a strong unique `SECRET_KEY`, configure `ALLOWED_HOSTS`, serve over HTTPS, use secure cookies, and configure backups and production-grade session handling.
