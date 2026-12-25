# 🍔 FastBite

A restaurant ordering and management system built with PHP, MySQL and JavaScript. Customers order from an online menu and track their order, while staff manage orders and the menu from an admin dashboard.

## Features

**Customers**
- Browse the menu and deals, add items to a cart and place dine-in or takeaway orders
- Choose "Pay at Counter" or "Online Payment" (recorded only; no payment gateway)
- Track an order using the Order ID and a private tracking code

**Admin**
- Secure sign-in with hashed passwords and CSRF protection
- View orders and update status: Pending, Preparing, Ready, Completed, Cancelled
- Add, edit, publish or hide menu items and deals
- Dashboard with today's orders, completed sales and popular items

**Automation (n8n)**
- Automatic order confirmation email to the customer
- Daily sales report sent by email

## Tech stack

PHP (PDO) · MySQL / MariaDB · HTML · CSS · JavaScript · n8n · Docker

## Setup (XAMPP)

1. Copy the `FastBite` folder into `xampp/htdocs/`.
2. Start **Apache** and **MySQL** from the XAMPP control panel.
3. Create a database named `fastbite_db` with the tables `menu_items`, `orders`, `order_items` and `admin_users`.
4. Import `menu_deals_migration.sql` to add categories, deals and sample menu items.
5. Check the database settings in `db.php`.
6. Open:
   - Website: `http://localhost/FastBite/`
   - Admin: `http://localhost/FastBite/admin_login.php`

> **Note:** The script that creates the base tables is not included in this repository yet.

## n8n (needed for emails)

The app posts each new order, including the customer's email, to `http://localhost:5678/webhook/fastbite-orders`. An n8n workflow (run with Docker) handles the confirmation email, and the daily sales report is also automated in n8n. Orders are still saved if n8n is not running. The workflow files are not included in this repository.
