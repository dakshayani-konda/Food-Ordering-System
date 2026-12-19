# 🍔 Food Ordering System — Web-Based Database Application

A responsive, web-based food ordering application built with **HTML5, CSS3 and JavaScript**, backed by a **relational SQL database** that stores menu, customer and order data.

The project is organised into separate **schema**, **seed data**, **query** and **front-end** files, so the database can be created and tested independently of the user interface.

![Food Ordering System](FoodOrderingSystem.png)

---

## 📌 About the Project

Restaurants and small food businesses need a simple way to keep menu items, customer details and orders in one place. This project shows how a clean relational database design can sit behind a simple web front end.

It demonstrates:

- Designing structured tables for **menu items, customers and orders**
- Loading **sample data** to test the database
- Writing **SQL queries** to retrieve and analyse stored records
- Building a **responsive front end** with HTML5, CSS3 and JavaScript

---

## ✨ Features

- 🍽️ Menu, customer and order data stored in a relational SQL database
- 🗂️ Structured tables created through a dedicated schema script
- 🧪 Ready-to-use sample data for quick testing
- 🔎 SQL queries to retrieve and analyse key order, customer and menu details
- 📱 Responsive front end that works on different screen sizes
- 🧩 Clean separation of database scripts and front-end files for easy setup

---

## 🛠️ Tech Stack

| Technology | Purpose |
| ---------- | ------- |
| **HTML5** | Page structure |
| **CSS3** | Styling and responsive layout |
| **JavaScript** | Front-end behaviour (`app.js`) |
| **SQL** | Database schema, sample data and queries |
| **MySQL Workbench** | Creating the database and running the scripts |
| **Git & GitHub** | Version control and source code management |

---

## 📁 Project Structure

```
Food-Ordering-System/
│
├── 01_schema.sql           # Creates the database and tables
├── 02_seed.sql             # Inserts sample data for testing
├── 03_queries.sql          # SQL queries to retrieve and analyse data
│
├── index.html              # Front-end page structure
├── style.css               # Styling and responsive layout
├── app.js                  # Front-end JavaScript logic
│
├── FoodOrderingSystem.png  # Project screenshot
└── README.md
```

---

## 🗄️ Database Setup

Run the SQL files **in this order**:

| Step | File | What it does |
| ---- | ---- | ------------ |
| 1 | `01_schema.sql` | Creates the database and the tables for menu items, customers and orders |
| 2 | `02_seed.sql` | Loads sample data into the tables |
| 3 | `03_queries.sql` | Contains queries to retrieve and analyse the stored records |

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/dakshayani-konda/Food-Ordering-System.git
cd Food-Ordering-System
```

### 2. Set up the database

1. Open **MySQL Workbench** and connect to your local server.
2. Open and run `01_schema.sql`.
3. Open and run `02_seed.sql`.
4. Open and run `03_queries.sql` to view the query results.

### 3. Run the front end

Open `index.html` in any modern web browser. No installation or build step is needed.

---

## 🔍 Sample Output

The `03_queries.sql` file retrieves stored records from the database, such as menu details, customer information and order details. Run it in MySQL Workbench after loading the seed data to see the results.

---

## 🔮 Future Enhancements

- Add a backend (for example, Java Spring Boot or Node.js) to connect the front end to the database
- Build REST APIs for menu, customer and order operations
- Add user authentication and role-based access
- Add a shopping cart with live order totals
- Add online payment integration
- Add order tracking and order history
- Deploy the application to the cloud

---

## 🎯 Learning Outcomes

- Relational database design with tables and keys
- Writing and testing SQL queries
- Building a responsive interface with HTML5, CSS3 and JavaScript
- Organising a project into clear, reusable files
- Using Git and GitHub for version control

---

## 👩‍💻 Author

**Dakshayani Konda**

[GitHub](https://github.com/dakshayani-konda) | [LinkedIn](https://www.linkedin.com/in/dakshayani-konda/)
