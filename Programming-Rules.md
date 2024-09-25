## 4. Programming Rules

We establish the following essential programming rules for the Zuca Store project, divided by categories:

### Controllers
- Do not use `echo` in controllers; all controllers should return views or JSON responses.
- Keep business logic in controllers and avoid presentation logic.

### Views
- All views must use Blade as the templating engine.
- All views should extend from the `layouts.app` layout to maintain a consistent structure.
- Avoid opening and closing PHP tags (`<?php ... ?>`) within views; use Blade syntax directly.

### Models
- Define clear validation rules using `FormRequest` whenever possible.
- Establish relationships between tables coherently using Eloquent ORM (e.g., `hasMany`, `belongsTo`).
- Follow a consistent naming convention for models and their attributes.

### Routes
- All routes must be associated with controllers, following the RESTful pattern.
- Use named routes to facilitate usage in views and avoid hardcoding URLs.
- Organize routes into groups based on functionality (e.g., admin routes and user routes).

### General Best Practices
- Comment the code clearly and concisely, especially in complex parts or where additional explanation is needed.
- Follow a consistent coding style and use automatic formatting tools if possible.
- Keep the code documentation up to date and accessible to all team members.

If any team member pushes code that does not follow the rules defined in this section, they should be referred to this documentation.
