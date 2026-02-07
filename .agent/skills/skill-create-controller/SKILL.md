---
name: skill-create-controller
description: Creates a Laravel controller with CRUD methods.
---

# Create Laravel Controller

This skill guides you through creating controllers for handling HTTP requests.

## When to use this skill

- When adding new routes that require business logic.
- When implementing CRUD operations for a resource.

## How to use it

### Create a Basic Controller

```bash
php artisan make:controller TaskController
```

### Implement CRUD Methods

Edit the controller to add your logic:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Task;
use Illuminate\Http\Request;

class TaskController extends Controller
{
    // List all tasks
    public function index()
    {
        $tasks = Task::latest()->get();
        return view('tasks', compact('tasks'));
    }

    // Store a new task
    public function store(Request $request)
    {
        $request->validate([
            'title' => 'required|max:255',
        ]);

        Task::create([
            'title' => $request->title,
        ]);

        return redirect()->back();
    }

    // Toggle task completion
    public function update(Task $task)
    {
        $task->update([
            'is_completed' => !$task->is_completed,
        ]);

        return redirect()->back();
    }

    // Delete a task
    public function destroy(Task $task)
    {
        $task->delete();
        return redirect()->back();
    }
}
```

### Define Routes

Add routes in `routes/web.php`:

```php
use App\Http\Controllers\TaskController;

Route::get('/', [TaskController::class, 'index'])->name('tasks.index');
Route::post('/tasks', [TaskController::class, 'store'])->name('tasks.store');
Route::patch('/tasks/{task}', [TaskController::class, 'update'])->name('tasks.update');
Route::delete('/tasks/{task}', [TaskController::class, 'destroy'])->name('tasks.destroy');
```

## Route Method Reference

| HTTP Method | Route Method | Use Case |
|-------------|--------------|----------|
| GET | `Route::get()` | Display data |
| POST | `Route::post()` | Create new resource |
| PATCH/PUT | `Route::patch()` | Update resource |
| DELETE | `Route::delete()` | Remove resource |

> [!TIP]
> Use `{task}` route parameter with type-hinted `Task $task` in controller methods for automatic model binding.
