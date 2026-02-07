# Laravel & MySQL Skills

A curated collection of AI agent skills for building and managing Laravel applications with MySQL. These skills are designed to streamline development workflows, from project initialization to advanced features.

## Overview

This repository provides a set of tools and guidelines for:
- **Project Setup**: Quickly initialize Laravel projects and configure environments.
- **Database Management**: Create MySQL databases and manage connections.
- **Backend Development**: Generate controllers, models, and migrations efficiently.
- **Frontend Development**: Create Blade views with Tailwind CSS integration.
- **Best Practices**: Enforce coding standards like using Eloquent ORM.

## Available Skills

The following skills are available in the `.agent/skills` directory:

| Skill | Description |
|-------|-------------|
| **Configure Laravel Env** | Sets up `.env` for database connections. |
| **Create Blade View** | Generates Tailwind-styled Blade views. |
| **Create Controller** | Scaffolds CRUD controllers. |
| **Create Eloquent Model** | Creates models with migrations. |
| **Create Laravel Project** | Initializes a new Laravel app via Composer. |
| **Create MySQL Database** | Creates databases using a Windows-friendly PHP script. |
| **Eloquent Requirement** | Guidelines enforcing Eloquent ORM usage. |
| **Run Laravel Serve** | Starts the local development server. |

## Usage

These skills are intended for use by AI agents to perform tasks autonomously or assist developers. Each skill path contains a `SKILL.md` file with detailed instructions and usage examples.

### Example Workflow

1.  **Initialize Project**: Use `skill-create-laravel-project`.
2.  **Setup Database**: Use `skill-create-mysql-database` and `skill-configure-laravel-env`.
3.  **Develop Features**: Use `skill-create-eloquent-model`, `skill-create-controller`, and `skill-create-blade-view`.
4.  **Run Server**: Use `skill-run-laravel-serve` to start the development server.

## Requirements

- **PHP**: 8.1 or higher
- **Composer**
- **MySQL**
- **Laravel**: 10.x or higher
