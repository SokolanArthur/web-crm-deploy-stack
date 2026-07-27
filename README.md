# Web CRM Deploy Stack

A Docker Compose infrastructure stack for deploying a public web landing page and a hidden CRM system. This project was built as a foundation to automate order management for a floral business, replacing paper-based tracking. 
The project demonstrates service isolation, Docker networking, and traffic routing via a Reverse Proxy.

## Architecture

* **Nginx (Reverse Proxy):** Single entry point. Routes traffic via subdomains:
  * `http://localhost` — serves static content (landing page).
  * `http://crm.localhost` — proxies requests to the isolated internal network (NocoDB).
* **NocoDB:** Database and order management environment. Hidden from direct external access.
* **PostgreSQL (17.10):** Primary database. Configured with healthchecks to ensure the proper startup sequence for dependent containers.

## Quick Start

1. Clone the repository:
   ```bash
   git clone [https://github.com/SokolanArthur/web-crm-deploy-stack.git](https://github.com/SokolanArthur/web-crm-deploy-stack.git)
   cd web-crm-deploy-stack
   ```

2. Create an `.env` file in the root directory and add your credentials:
   ```env
   POSTGRES_USER=your_username
   POSTGRES_PASSWORD=your_secure_password
   POSTGRES_DB=your_database_name
   ```

3. Deploy the infrastructure:
   ```bash
   docker compose up -d
   ```

---

# Шаблон для разработки упрощённых WEB-CRM приложений

Инфраструктурный стек на базе Docker Compose для развертывания публичной веб-визитки и скрытой CRM-системы. Проект создавался как фундамент для автоматизации учета заказов цветочного бизнеса, чтобы уйти от бумажных записей. 
Проект демонстрирует изоляцию сервисов, работу с Docker-сетями и маршрутизацию трафика через Reverse Proxy.

## Архитектура

* **Nginx (Reverse Proxy):** Единая точка входа. Разводит трафик по поддоменам:
  * `http://localhost` — отдает статический контент.
  * `http://crm.localhost` — проксирует запросы во внутреннюю закрытую сеть к NocoDB.
* **NocoDB:** Среда управления базами данных и заказами. Скрыта от прямого внешнего доступа.
* **PostgreSQL (17.10):** Основная база данных.

## Быстрый старт

1. Склонируйте репозиторий:
   ```bash
   git clone [https://github.com/SokolanArthur/web-crm-deploy-stack.git](https://github.com/SokolanArthur/web-crm-deploy-stack.git)
   cd web-crm-deploy-stack
   ```

2. Создайте файл `.env` в корне проекта и добавьте учетные данные:
   ```env
   POSTGRES_USER=your_username
   POSTGRES_PASSWORD=your_secure_password
   POSTGRES_DB=your_database_name
   ```

3. Поднимите инфраструктуру:
   ```bash
   docker compose up -d
   ```
