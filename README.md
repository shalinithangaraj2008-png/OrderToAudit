# 📦 OrderToAudit
### Order-to-Production, Inventory & Audit Management System

## 📌 Project Overview

**OrderToAudit** is a web-based management system designed to streamline the complete business workflow from customer order creation to production, inventory management, invoicing and audit tracking.

The system helps small-scale manufacturing businesses manage customer orders, monitor raw materials, track finished goods and maintain transparent stock movement records.

## 🎯 Objectives

- Simplify customer order management.
- Monitor raw material availability and consumption.
- Track production output and rejected quantities.
- Automatically update finished goods inventory.
- Generate invoices with GST calculations.
- Maintain stock movement and transaction history.
- Improve transparency through inventory auditing.

## ✨ Key Features

### 1. Dashboard
- View total orders received.
- Monitor finished goods stock.
- Track raw material availability.
- View outstanding invoice amounts.

### 2. Sales Order Management
- Create and manage customer orders.
- Track order status.
- Approve orders for invoicing.

### 3. Production Management
- Record production runs.
- Track planned quantity and actual output.
- Record rejected quantities and production waste.
- Calculate raw material consumption using Bill of Materials (BOM).

### 4. Inventory Management
- Monitor raw material stock.
- Automatically deduct consumed materials.
- Update finished goods stock after production.
- Maintain stock movement records.

### 5. Invoice Management
- Generate customer invoices.
- Calculate taxable value and GST.
- Maintain invoice records.
- Generate PDF tax invoices.

### 6. Audit & Ledger Management
- Maintain raw material and finished goods ledgers.
- Record opening balances.
- Track production consumption and stock movements.
- Support inventory verification and traceability.

## 🔄 Project Workflow

Customer Order → Order Approval → Production Planning → Raw Material Consumption → Finished Goods Update → Invoice Generation → Dispatch → Audit & Tracking

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| SQLite | Database management |
| HTML | Web page structure |
| CSS | User interface styling |
| JavaScript | Frontend interactions |
| ReportLab | PDF invoice generation |

## 🗄️ Database Structure

The application uses SQLite with the following tables:

- Users
- Customers
- Products
- Materials
- BOM (Bill of Materials)
- Orders
- Runs
- Invoices
- Ledger

## ⚙️ Installation & Setup

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the project folder

```bash
cd OrderToAudit
```

### Step 3: Create a virtual environment

```bash
python -m venv .venv
```

### Step 4: Activate the environment (Windows)

```bash
.venv\Scripts\activate
```

### Step 5: Install dependencies

```bash
pip install flask reportlab
```

### Step 6: Run the application

```bash
python app.py
```

### Step 7: Open in browser

```text
http://127.0.0.1:5000
```

## 💡# OrderToAudit
A Python Flask-based web application for managing customer orders, production, raw material inventory, GST invoicing, stock tracking, and audit records in a unified system.
