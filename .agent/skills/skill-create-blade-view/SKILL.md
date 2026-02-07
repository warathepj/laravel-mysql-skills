---
name: skill-create-blade-view
description: Creates a Blade view with modern Tailwind CSS styling.
---

# Create Blade View

This skill guides you through creating Blade templates with a premium, modern design using Tailwind CSS.

## When to use this skill

- When creating frontend views for your Laravel application.
- When you want a polished, professional UI without complex setup.

## How to use it

### Create View File

Create a `.blade.php` file in `resources/views/`:

```bash
resources/views/tasks.blade.php
```

### Basic Structure with Tailwind CDN

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Task Manager</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Outfit', sans-serif; }
        .glass {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
    </style>
</head>
<body class="bg-gradient-to-br from-purple-600 to-blue-500 min-h-screen p-8">
    <div class="max-w-2xl mx-auto">
        <!-- Your content here -->
    </div>
</body>
</html>
```

### Form with CSRF Protection

```html
<form action="{{ route('tasks.store') }}" method="POST">
    @csrf
    <input type="text" name="title" required>
    <button type="submit">Add</button>
</form>
```

### Loop Through Data

```html
@forelse($tasks as $task)
    <div>{{ $task->title }}</div>
@empty
    <p>No tasks yet.</p>
@endforelse
```

### PATCH/DELETE Forms

```html
<!-- Toggle (PATCH) -->
<form action="{{ route('tasks.update', $task) }}" method="POST">
    @csrf
    @method('PATCH')
    <button type="submit">Toggle</button>
</form>

<!-- Delete -->
<form action="{{ route('tasks.destroy', $task) }}" method="POST">
    @csrf
    @method('DELETE')
    <button type="submit">Delete</button>
</form>
```

## Design Tips

| Design Element | Implementation |
|----------------|----------------|
| Glassmorphism | `backdrop-filter: blur()` with transparent background |
| Gradients | `bg-gradient-to-br from-purple-600 to-blue-500` |
| Hover Effects | `hover:scale-105 transition-all` |
| Modern Font | Google Fonts: Inter, Outfit, or Roboto |

> [!TIP]
> Use Tailwind CDN for rapid prototyping. For production, install Tailwind via npm for better performance.
