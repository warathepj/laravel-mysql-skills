---
name: skill-configure-laravel-env
description: Configures the Laravel .env file for database connection.
---

# Configure Laravel Environment

This skill guides you through configuring the `.env` file to connect your Laravel application to a MySQL database.

## When to use this skill

- Immediately after creating a new Laravel project.
- When changing database configurations.

## How to use it

1.  Open the `.env` file in the root of your Laravel project.
2.  Locate the database configuration section and update it as follows:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=myapp_db
DB_USERNAME=root
DB_PASSWORD=your_password
```

> [!TIP]
> The default MySQL port is `3306`, but some setups (e.g., XAMPP, Docker) may use a different port like `3307`. Always verify your MySQL port.

*Note: Replace `myapp_db`, `root`, and `your_password` with your actual database name, username, and password.*

### Prerequisite: Create Database

If the `mysql` command is not available on your system (common on Windows), use the **skill-create-mysql-database** skill which provides a PHP script alternative.

If `mysql` is available:
```sql
CREATE DATABASE myapp_db;
```

### Verification
Run migrations to test the connection:

```bash
php artisan migrate
```

