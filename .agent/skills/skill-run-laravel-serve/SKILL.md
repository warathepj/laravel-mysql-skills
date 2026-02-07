---
name: skill-run-laravel-serve
description: specific skill to Run the Laravel local development server.
---

# Run Laravel Serve

This skill explains how to start the local development server for Laravel.

## When to use this skill

- When you want to preview your application locally.
- During the development process to see changes in real-time.

## How to use it

1.  Open your terminal and navigate to your project directory.
2.  Run the following command:

```bash
php artisan serve
```

3.  Access the application in your browser at:
    `http://127.0.0.1:8000`

### Troubleshooting
If port 8000 is in use, you can specify a different port:

```bash
php artisan serve --port=8080
```
