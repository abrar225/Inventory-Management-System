<picture><source media="(prefers-reduced-motion: reduce)" srcset=".github/readme/hero-still.webp"><img src=".github/readme/hero.webp" width="100%" alt="Inventory Manager, moving through products, purchases and sales"></picture>

# Inventory Management System

A Django app that keeps stock honest. Every purchase, sale and correction is written to a history, so you can always see why a number changed.

[Apps](apps/) · [Settings](config/) · [Documentation](docs/) · [Engineering rules](CONSTITUTION.md)

## What it does

- **Dashboard:** stock value, low stock alerts, and this month's sales and purchases.
- **Catalogue:** products, categories, suppliers and reorder levels.
- **Purchases:** Draft, Ordered, Received or Cancelled. Receiving an order adds the stock.
- **Sales:** each completed sale checks the stock, reduces it and creates an invoice.
- **Adjustments:** Increase, Decrease, Correction, Damage, Return or Lost, each with a reason.
- **Reports:** inventory value, sales and purchases, with CSV downloads.
- **Audit log:** who changed what, and when.

## Who can do what

| | Administrator | Inventory Manager | Sales Staff |
|---|:---:|:---:|:---:|
| View products and stock | ✓ | ✓ | ✓ |
| Record sales | ✓ | ✓ | ✓ |
| Manage products and suppliers | ✓ | ✓ | |
| Create and receive purchases | ✓ | ✓ | |
| Adjust stock | ✓ | ✓ | |
| Manage users and read the audit log | ✓ | | |

The rules live in [`permissions.py`](apps/accounts/permissions.py).

## Run it

You need Python 3.13 and Node.js. SQLite is fine for trying it out, and PostgreSQL is the choice for real use.

```bash
git clone https://github.com/abrar225/Inventory-Management-System.git
cd Inventory-Management-System
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements/dev.txt
cp .env.example .env
```

In `.env`, set your own `SECRET_KEY`, and set `DATABASE_URL=sqlite:///db.sqlite3` if you want SQLite. Then:

```bash
npm install
npm run build:css
python manage.py migrate
python manage.py seed_demo_data
python manage.py createsuperuser
python manage.py runserver
```

Open <http://127.0.0.1:8000>. The demo data adds sample products, orders and user accounts, so never load it on a public server.

## How it's built

Pages are rendered by Django 5.2 with Tailwind CSS, HTMX and Alpine.js. The rules sit in each app's `services.py`, and stock changes run inside a database transaction. If one part fails, nothing is saved.

## Test it

```bash
pytest
```

When last run on 23 December 2026, 115 of 118 tests passed. The three that failed are in reporting. They use fixed dates from July that fall outside the default report period.

The [`docs`](docs/) folder has the requirements, database design and screen flows. They describe the plan, so check the code where the two differ.
