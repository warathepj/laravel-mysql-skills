---
name: skill-eloquent-requirement
description: Specifies that Eloquent is the required ORM for Laravel projects.
---

# Laravel Eloquent Requirement

This project uses **Eloquent ORM** as the standard for all database interactions.

## When to use this skill

- This is a mandatory standard for all database-related work in this project.
- Use Eloquent for all CRUD operations, relationships, and data management.

## Why Eloquent is Required

Eloquent is the default ORM for Laravel and is mandatory for this project because:

-   **Seamless Integration**: It is tightly integrated with Laravel's migrations, factories, and seeders.
-   **Standardized Syntax**: Ensures all database code is consistent and readable across the team.
-   **Native Features**: Provides built-in support for relationships, soft deletes, and event handling.
-   **No Extra Setup**: Requires zero additional configuration or library management.

## Standard Practice

All developers should use Eloquent models and the query builder for all database tasks. Avoid using raw SQL or other ORMs like Doctrine.
