---
name: skill-create-mysql-database
description: Creates a MySQL database using a PHP script (Windows-friendly).
---

# Create MySQL Database

This skill provides a PHP script to create a MySQL database when the `mysql` command-line tool is not available (common on Windows).

## When to use this skill

- When the `mysql` command is not recognized on your system.
- When you need to create a database programmatically from environment variables.
- As an alternative to manual database creation.

## How to use it

1. Create a file named `create_db.php` in your Laravel project root:

```php
<?php
// Custom .env parser for Laravel format
$envFile = __DIR__ . '/.env';
if (!file_exists($envFile)) {
    die(".env file not found\n");
}

$envVars = [];
$lines = file($envFile, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);
foreach ($lines as $line) {
    // Skip comments
    if (strpos(trim($line), '#') === 0) continue;
    
    $pos = strpos($line, '=');
    if ($pos !== false) {
        $key = trim(substr($line, 0, $pos));
        $value = trim(substr($line, $pos + 1));
        // Remove quotes if present
        $value = trim($value, '"\'');
        $envVars[$key] = $value;
    }
}

$servername = $envVars['DB_HOST'] ?? '127.0.0.1';
$username = $envVars['DB_USERNAME'] ?? 'root';
$password = $envVars['DB_PASSWORD'] ?? '';
$dbname = $envVars['DB_DATABASE'] ?? 'laravel';
$port = (int)($envVars['DB_PORT'] ?? 3306);

// Create connection
$conn = new mysqli($servername, $username, $password, "", $port);

// Check connection
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error . "\n");
}

// Create database
$sql = "CREATE DATABASE IF NOT EXISTS `$dbname`";
if ($conn->query($sql) === TRUE) {
    echo "Database '$dbname' created successfully\n";
} else {
    echo "Error creating database: " . $conn->error . "\n";
}

$conn->close();
?>
```

2. Run the script:
```bash
php create_db.php
```

> [!IMPORTANT]
> Never hardcode credentials in PHP files. Always read from environment variables as shown above.

## Why not use `parse_ini_file`?

Laravel's `.env` file format contains special characters (like `=` in base64 keys) that cause `parse_ini_file()` to fail. The custom parser above handles these correctly.

## After Database Creation

Once the database is created, you can delete `create_db.php` and proceed with migrations:
```bash
php artisan migrate
```
