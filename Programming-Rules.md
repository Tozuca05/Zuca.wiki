# Programming Rules

We establish the following essential programming rules for the Zuca Store project, divided by categories:

### Controllers
- Do not use `echo` in controllers; all controllers should return views, redirect or JSON responses.
- Keep business logic in controllers and avoid presentation logic.
- Validations must not go here, they should go in the respective model

### Views
- All views must use Blade as the templating engine.
- All views should extend from the `layouts.app` layout to maintain a consistent structure.
- Avoid opening and closing PHP tags (`<?php ... ?>`) within views; use Blade syntax directly.

### Models
- Establish relationships between tables coherently using Eloquent ORM (e.g., `hasMany`, `belongsTo`).
- Follow a consistent naming convention for models and their attributes.

### Routes
- All routes must be associated with controllers, following the RESTful pattern.
- Use named routes to facilitate usage in views and avoid hardcoding URLs.
