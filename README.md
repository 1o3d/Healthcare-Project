# Healthcare Project — Pharmacy Management System

A Django web application for managing pharmacy and healthcare records, built as a database-focused final project (Fall 2024). The system models the relationships between customers, healthcare representatives, distributors, medications, prescriptions, and insurance coverage.

[TODO: add 2–3 screenshots — home page, a role dashboard, and a customer detail page]

## Features

- **Accounts & roles** — Sign up, log in, and log out, with separate pages for regular users, healthcare representatives, and distributors.
- **Customer records** — Customer profiles with contact details (emails and phone numbers modelled separately), allergies, and associated illnesses.
- **Medications & inventory** — Medication catalogue with ingredients, stock/inventory tracking, and distributor information.
- **Prescriptions & orders** — Prescription records linked to customers and medications, with prescription orders.
- **Insurance** — Insurance plans and coverage linked to customers.
- **Customer detail views** — A per-customer page bringing their related records together.

## Tech stack

- **Backend:** Python, Django 5.1
- **Database:** SQLite (`pharmacy.db`)
- **Frontend:** Django templates, HTML, CSS, static assets

## Data model highlights

The schema is the core of this project. Key models include `Customer`, `HealthCareRepresentative`, `Distributer`, `Medication`, `Ingredient`, `Inventory`, `Prescription`, `PrescriptionOrder`, `InsurancePlan`, `InsuranceCoverage`, `Allergy`, and `AssociatedIllnesses` — with contact details normalized into separate `CustomerEmail` / `CustomerPhone` and `RepresentativeEmail` / `RepresentativePhone` tables.

## Running locally

```bash
git clone https://github.com/1o3d/Healthcare-Project.git
cd Healthcare-Project
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install "Django>=5.1,<5.2"
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000/ in your browser.

## What I learned

- Designing a normalized relational schema for a domain with many-to-many relationships (customers ↔ medications, prescriptions ↔ orders, plans ↔ coverage)
- Structuring a Django project with forms, templates, and role-based views
- Working with authentication flows and per-user detail pages

## Future improvements

- Add automated tests for models and views
- Rename the `testapp` app to something descriptive (e.g. `pharmacy_app`)
- Move the database file and IDE files out of version control and add seed data instead
- Add search/filtering for medications and customers
