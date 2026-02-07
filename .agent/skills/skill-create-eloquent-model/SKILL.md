---
name: skill-create-eloquent-model
description: Creates an Eloquent model with migration using artisan command.
---

# Create Eloquent Model

This skill guides you through creating an Eloquent model with its corresponding database migration.

## When to use this skill

- When adding a new database entity to your application.
- When you need both a model and migration file.

## How to use it

### Create Model with Migration

```bash
php artisan make:model ModelName -m
```

The `-m` flag creates an associated migration file.

**Example:**
```bash
php artisan make:model Task -m
```

This creates:
- `app/Models/Task.php` - The Eloquent model
- `database/migrations/YYYY_MM_DD_HHMMSS_create_tasks_table.php` - The migration

### Define Fillable Fields

After creation, add `$fillable` to protect against mass assignment:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Task extends Model
{
    protected $fillable = ['title', 'is_completed'];
}
```

### Define Migration Schema

Edit the migration file to add your columns:

```php
public function up(): void
{
    Schema::create('tasks', function (Blueprint $table) {
        $table->id();
        $table->string('title');
        $table->boolean('is_completed')->default(false);
        $table->timestamps();
    });
}
```

### Run Migrations

```bash
php artisan migrate
```

## Common Column Types

| Type | Example |
|------|---------|
| String | `$table->string('name');` |
| Text | `$table->text('description');` |
| Integer | `$table->integer('count');` |
| Boolean | `$table->boolean('is_active')->default(false);` |
| Timestamp | `$table->timestamp('published_at')->nullable();` |
| Foreign Key | `$table->foreignId('user_id')->constrained();` |
