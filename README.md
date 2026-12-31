# DineFlow POS — Complete Restaurant Management System

A full-stack Restaurant POS and Management System built with **React JS** (frontend), **Python / Django / Django REST Framework** (backend), and **PostgreSQL** (database via Django ORM).

## Key Features
- **POS Dashboard**: Flat 2D interface with Recent Orders strip (filters + preparation progress bars), Menu Categories strip (admin CRUD), searchable/filterable image-based Product Menu Grid (Veg/Non-Veg, Popular/Trending, Availability, Price filter, Variants & Add-ons), and Right-Side Order Panel (Order Type, Customer/Waiter/Table selection, Cart with inline notes, live backend-verified payment summary, Place Order / Pay / Print Bill / Invoice PDF / Draft / Cancel / Void / Transactions).
- **Kitchen Display System (KDS)**: Auto-refreshing 4-column board (New, Preparing, Ready, Completed) with special instructions and one-click status updates.
- **Table Management**: 2D floor plan grouped by section with Available/Occupied/Reserved/Cleaning statuses, table transfer, and merge/unmerge support.
- **Reservation Management**: Bookings, table assignment, guest count, confirm/seat/complete/cancel workflow, and history.
- **Customer Management**: CRM directory, notes, total spending, visit count, and order history.
- **Food & Menu Management**: Add/edit/delete dishes, image upload, categories, veg/non-veg, variants, add-ons, and recipe ingredient mapping.
- **Inventory Management**: Raw materials, low-stock alerts, Stock In/Out/Wastage tracking, suppliers, purchase records, stock ledger, and automatic ingredient deduction on order completion.
- **Billing & Invoices**: Cash, UPI, Card, and Split payments, printable tax invoice modal, and ReportLab PDF generation.
- **Reports & Analytics**: Daily sales chart, category-wise breakdown, best-selling items, payment-wise report, cancelled orders, tax totals, date filters, and CSV downloads.
- **Role-Based Access**: Super Admin, Restaurant Owner, Manager, Cashier, Waiter, and Kitchen Staff.

## Project Structure
```
├── backend/
│   ├── config/          # Django settings, urls, wsgi, asgi, exception handler
│   ├── apps/            # accounts, settings_app, customers, categories, products,
│   │                    # tables, reservations, inventory, orders, payments, kitchen, reports
│   ├── media/products/  # Uploaded & seeded dish photography
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/             # components, context, hooks, layouts, pages, services, styles
│   ├── package.json
│   └── vite.config.js
├── .env.example
└── README.md
```

## Setup Instructions

### 1. PostgreSQL Database Setup
```sql
CREATE DATABASE dineflow_pos;
CREATE USER postgres WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE dineflow_pos TO postgres;
```
Copy `backend/.env.example` to `backend/.env` and set `USE_SQLITE=false` with your PostgreSQL credentials (or `DATABASE_URL`).

### 2. Backend Setup
```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate  |  Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_dineflow
python manage.py runserver 0.0.0.0:8000
```

### 3. Frontend Setup & Production Build
```bash
cd frontend
npm install
npm run build      # Built bundle is served directly by Django at http://127.0.0.1:8000
# Or run dev server with hot reload:
npm run dev        # http://localhost:5173 (proxies /api and /media to :8000)
```

## Default Role Accounts (Seeded)
| Role | Username | Password |
| --- | --- | --- |
| Super Admin | `admin` | `admin123` |
| Owner | `owner` | `owner123` |
| Manager | `manager` | `manager123` |
| Cashier | `cashier` | `cashier123` |
| Waiter | `waiter` | `waiter123` |
| Kitchen Staff | `kitchen` | `kitchen123` |
