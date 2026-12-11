# 💰 Auction House

<p align="center">
  <a href="https://github.com/lucas-h-rosa/auction-house-desktop">
    <img src="https://img.shields.io/badge/GitHub-auction--house--desktop-181717?style=for-the-badge&logo=github">
  </a>
  <a href="https://www.linkedin.com/in/lucas-hochmann-rosa">
    <img src="https://img.shields.io/badge/LinkedIn-Lucas_Hochmann_Rosa-0A66C2?style=for-the-badge&logo=linkedin">
  </a>
  <a href="#-technologies">
    <img src="https://img.shields.io/badge/Java-Swing-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white">
  </a>
  <a href="#-technologies">
    <img src="https://img.shields.io/badge/MySQL-JDBC-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-2ea44f?style=for-the-badge">
  </a>
</p>

<p align="center"><a href="README.md">🇧🇷 Português</a> · 🇺🇸 English</p>

> Java desktop application to register auction house products and follow sales, built as a hands-on assignment of the Systems Development technical course to practice versioning with Git and GitHub.

---

## 📌 Overview

**Auction House** simulates the basics of an auction system: it registers products, lists those for sale, marks a product as sold and shows sales on a dedicated screen. The interface uses **Java Swing** with NetBeans forms and data is stored in **MySQL**.

**Status:** in development.

<p align="center">
  <img src="docs/cover.webp" alt="Product registration and product list screens of the Auction House" width="820">
</p>

---

## ✨ Key Features

- Product registration with success and error messages.
- Database persistence.
- List of available products.
- Selling a product, updating its status to **Vendido** (sold).
- Dedicated sold products screen.
- Navigation between screens in a single window using `CardLayout`.
- Custom alerts with `JDialog` that dim the background.
- Read-only tables.

---

## 🧭 Table of Contents

- [Architecture](#️-architecture)
- [Tech Stack](#-tech-stack)
- [Project Ground Rules](#-project-ground-rules)
- [Requirements](#️-requirements)
- [Installation](#-installation)
- [Environment Variables](#-environment-variables)
- [Usage](#️-usage)
- [Interface](#️-interface)
- [Business Rules](#-business-rules)
- [Suggested Local Tests](#-suggested-local-tests)
- [Disclaimer](#️-disclaimer)
- [Author](#‍-author)
- [License](#-license)

---

## 🏗️ Architecture

```text
auction-house-desktop/
├── nbproject/                   # NetBeans project settings
├── src/
│   ├── conectaDAO.java          # JDBC connection to MySQL
│   ├── ProdutosDAO.java         # data access (register, query and sell)
│   ├── ProdutosDTO.java         # data transfer object (product)
│   ├── cadastroVIEW.java/.form  # registration screen (JFrame)
│   ├── listagemVIEW.java/.form  # listing screen (JPanel)
│   ├── vendasVIEW.java/.form    # sold products screen (JPanel)
│   ├── AlertaDialog.java/.form  # custom alert modal
│   └── AlertaUtil.java          # alert helper
├── sql/
│   └── init.sql                 # database creation and seed data
├── docs/
│   └── cover.webp               # cover used in docs and the portfolio
├── portfolio.json               # metadata read by the portfolio
├── README.md / README.en.md
└── LICENSE
```

---

## 🧰 Tech Stack

- Java 18+ and Java Swing (NetBeans forms)
- MySQL and JDBC
- Git and GitHub

---

## 📐 Project Ground Rules

- **User interface and documentation in Portuguese**; commits follow Conventional Commits.
- Class and method names (`cadastroVIEW`, `ProdutosDAO`, `venderProduto`) follow the course assignment and are therefore in Portuguese. In new projects, the logic is written in English.
- The database name and credentials are not in the code: they come from environment variables (see below).
- Branches: `develop` for day-to-day work and `main` as the stable version.

---

## ⚙️ Requirements

- JDK 18 or later
- MySQL installed and running
- NetBeans IDE (recommended)
- Git

---

## 🔧 Installation

```bash
git clone https://github.com/lucas-h-rosa/auction-house-desktop
cd auction-house-desktop
```

Import the database script, which creates the `auction_house` schema, the `produtos` table and a few seed records:

```sql
SOURCE sql/init.sql;
```

The MySQL JDBC driver is not versioned (`*.jar` is in `.gitignore`): add `mysql-connector-j` to the project library in NetBeans.

---

## 🔐 Environment Variables

| Variable | Description | Default |
|---|---|---|
| `DB_HOST` | MySQL host | `localhost` |
| `DB_PORT` | MySQL port | `3306` |
| `DB_NAME` | Database name | `auction_house` |
| `DB_USER` | User | `root` |
| `DB_PASSWORD` | Password | empty |

The JDBC URL uses `useSSL=false`, meant for local environments.

---

## ▶️ Usage

1. Open NetBeans and go to **File → Open Project**.
2. Select the `auction-house-desktop` folder.
3. Run the project from the IDE.

---

## 🖥️ Interface

| Screen | Purpose |
|--------|---------|
| Product registration | Register new products for auction |
| Product list | Show available products and allow selling |
| Sold products | Show only items with `Vendido` status |
| Alert | Show validations and warnings |

---

## 📋 Business Rules

- Each product has a unique identifier.
- A new product starts as **A Venda** (for sale); selling changes it to **Vendido** (sold).
- Sold products leave the available list and appear on the sales screen.

---

## 🧪 Suggested Local Tests

1. Run `sql/init.sql` in MySQL.
2. Open the project in NetBeans and run it.
3. Register a product and confirm it was saved.
4. Sell the product in the list and check it leaves the available items.
5. Open **Consultar Vendas** and check the product shows as sold.

> The project has no automated test suite.

---

## ⚠️ Disclaimer

Study project: there is no authentication and the database connection is meant for local use.

---

## 👨‍💻 Author

**Lucas Hochmann Rosa**

- Repository: <https://github.com/lucas-h-rosa/auction-house-desktop>
- GitHub: <https://github.com/lucas-h-rosa>
- LinkedIn: <https://www.linkedin.com/in/lucas-hochmann-rosa>
- Email: <contato.lucashrosa@gmail.com>

---

## 📄 License

Distributed under the MIT License. See [LICENSE](./LICENSE).

---
