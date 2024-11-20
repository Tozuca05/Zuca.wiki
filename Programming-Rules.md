# Zuca Store Programming Rules

### Controllers

- All controllers must specify their return types (View, RedirectResponse, JsonResponse)
- Controllers should use dependency injection when possible
- Avoid complex logic in constructors
- Use union return types when a method can return multiple types (example: `JsonResponse|RedirectResponse`)
- Use `viewData` as associative array to pass data to views
- Maintain consistency in viewData keys ('title', 'subtitle', etc.)
- Use session helpers (`session()->get()`, `session()->put()`)
- Implement existence verification before accessing session data
- Clean session data after use when appropriate
- Use try-catch for specific exceptions

  ```bash
  // Correct example
  public function show(string $id): View|RedirectResponse
  {
      try {
          $order = Order::findOrFail($id);
      } catch (ModelNotFoundException $e) {
          return redirect()->route('order.index')
              ->with('error', 'Order not found.');
      }
  }

### Views

- Use directory structure `resources/views/controllerName/`
- Maintain consistency in blade file naming
- Implement reusable layouts
- Use Blade directives instead of pure PHP
- Implement yields for dynamic content
- Use includes for reusable components
- Use `__()` helper for all static texts
- Organize translations by context in separate files
- Maintain consistency in translation keys

  ```bash
  {{-- Correct example --}}
  <h1>{{ __('product.title') }}</h1>

  {{-- Avoid --}}
  <h1>Products List</h1>

### Models

- Implement getters and setters for all attributes
- Use specific return types for methods
- Define relationships using clear and descriptive methods
- Name relationships descriptively and consistently
- Use eager loading when necessary to avoid N+1
- Implement scope queries for common queries

  ```bash
  // Correct example
  public function getItems(): HasMany
  {
      return $this->hasMany(Item::class);
  }

### Routes
- Each route must be associated with an alias. This alias should be defined in the following format: 'controllerName.controllerMethod'.
- Each route must be associated with a controller method.
- Routes must not have application logic in them.
- Each route must be defined with string-based reference exclusively. For example:

  ```bash
  Route::get('/products', 'App\Http\Controllers\ProductController@index')->name('product.index');
