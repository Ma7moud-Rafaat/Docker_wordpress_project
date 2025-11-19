# Dockerized WordPress Project

A complete **WordPress development environment** using **Docker Compose**, including a MySQL database with persistent storage.

---

## 🐳 Project Structure

- **wordpress** – WordPress container running Apache and PHP.
- **mysql_db** – MySQL container for database storage.
- **volumes** – Persistent storage for MySQL data.

---

## ⚙️ Features

- Multi-container setup using **Docker Compose**  
- Persistent MySQL storage with Docker volumes  
- Environment variables for secure configuration  
- Automatic container dependency management (`depends_on`)  
- Easy to spin up, portable, and reproducible environment

---

## 🚀 Getting Started

1. Clone the repository:
```bash
git clone https://github.com/Ma7moud-Rafaat/Docker_wordpress_project.git
cd Docker_wordpress_project
