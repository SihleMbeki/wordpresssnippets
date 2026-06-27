# Gutenberg / Block Editor

=== Minimal theme.json ===

📄 TEMPLATE FILE: theme.json

--- SNIPPET ---
```json
{
  "version": 2,
  "settings": {
    "layout": {
      "contentSize": "840px",
      "wideSize": "1100px"
    },
    "color": {
      "palette": [
        { "slug": "primary", "name": "Primary", "color": "#1f4bff" }
      ]
    }
  }
}
```

--- BEFORE (static HTML) ---
```html
<div class="content">
  <h2>Editor content</h2>
  <p>Block styles are hard-coded in the old template.</p>
</div>
```

--- AFTER (WordPress PHP) ---
```json
{
  "version": 2,
  "settings": {
    "layout": {
      "contentSize": "840px",
      "wideSize": "1100px"
    },
    "color": {
      "palette": [
        { "slug": "primary", "name": "Primary", "color": "#1f4bff" }
      ]
    }
  }
}
```

=== Editor stylesheet registration ===

📄 TEMPLATE FILE: functions.php

--- SNIPPET ---
```php
<?php // Open PHP.
add_editor_style( 'assets/css/editor.css' ); // Register the block editor stylesheet.
?>
```

--- BEFORE (static HTML) ---
```html
<link rel="stylesheet" href="/css/editor.css">
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
add_editor_style( 'assets/css/editor.css' ); // Register the block editor stylesheet.
?>
```

--- FUNCTIONS.PHP ---
```php
<?php // Open PHP.
add_editor_style( 'assets/css/editor.css' ); // Register the block editor stylesheet.
?>
```
