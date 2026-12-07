# CouBooks

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PHP 8.2+](https://img.shields.io/badge/PHP-8.2%2B-777bb4.svg)](https://www.php.net/)
[![Symfony 7.2](https://img.shields.io/badge/Symfony-7.2-000000.svg)](https://symfony.com/)

**CouBooks** is a course-material and textbook reservation web application prototype built with **Symfony 7.2**, **Twig**, and **Doctrine ORM** as part of the **KU Leuven Web Technology** coursework (Electronics & ICT Engineering Technology).

---

## Tech Stack

- **Backend:** PHP 8.2+, Symfony 7.2 (`framework-bundle`, `routing`, `form`, `console`)
- **Templating & Assets:** Twig (`templates/`), custom responsive CSS (`public/css/`)
- **Persistence:** Doctrine DBAL & ORM 3.x with Migrations (`migrations/`)
- **Containerized Database:** Docker Compose (`compose.yaml`)

---

## Getting Started

### Prerequisites

- **PHP 8.2+** with `ctype`, `iconv`, and PDO (`pdo_mysql` / `pdo_pgsql` / `pdo_sqlite`)
- **[Composer](https://getcomposer.org/)** (installed globally)
- *(Optional)* **Docker & Docker Compose** and **[Symfony CLI](https://symfony.com/download)**

### Installation

```bash
git clone https://github.com/Jduroncortiz/coubooks.git
cd coubooks

# 1. Configure local environment variables
cp .env.example .env
# Edit .env to set APP_SECRET and DATABASE_URL

# 2. Install PHP dependencies
composer install

# 3. (Optional) Start containerized database
docker compose up -d

# 4. Run the local development server
php -S 127.0.0.1:8000 -t public
# or: symfony server:start
```

Visit `http://127.0.0.1:8000` in your browser.

---

## Project Structure

```text
coubooks/
├── bin/console          # Symfony CLI entrypoint
├── config/              # Bundles, routes, Doctrine & Twig configuration
├── migrations/          # Doctrine database migrations
├── public/              # Web root (index.php, CSS stylesheets & fonts)
├── src/
│   ├── Controller/      # HTTP route controllers (MainController, HelloWorldController)
│   ├── Entity/          # Doctrine ORM entities
│   └── Repository/      # Doctrine repositories
├── templates/           # Twig layouts & views (home, reservation, feedback, about)
├── .env.example         # Environment configuration template
└── compose.yaml         # Docker Compose database service definition
```

---

## License

Released under the [MIT License](LICENSE).
