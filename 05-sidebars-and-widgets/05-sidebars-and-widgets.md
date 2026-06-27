# Sidebars & Widgets

=== Register a sidebar ===

📄 TEMPLATE FILE: functions.php

--- SNIPPET ---
```php
<?php // Open PHP.
function yourtheme_register_sidebars() { // Register theme sidebars.
    register_sidebar( array( // Register a sidebar.
        'name' => __( 'Main Sidebar', 'your-textdomain' ), // Sidebar label.
        'id' => 'sidebar-main', // Sidebar ID.
        'before_widget' => '<aside class="widget">', // Opening widget wrapper.
        'after_widget' => '</aside>', // Closing widget wrapper.
        'before_title' => '<h3 class="widget-title">', // Opening widget title.
        'after_title' => '</h3>', // Closing widget title.
    ) ); // End the sidebar registration.
}
add_action( 'widgets_init', 'yourtheme_register_sidebars' ); // Hook the sidebar registration.
?>
```

--- BEFORE (static HTML) ---
```html
<aside class="sidebar">
  <h3>Recent Articles</h3>
  <p>Updates from the studio blog.</p>
</aside>
```

--- AFTER (WordPress PHP) ---
```php
<aside class="sidebar">
  <?php dynamic_sidebar( 'sidebar-main' ); // Output the registered sidebar widgets. ?>
</aside>
```

--- FUNCTIONS.PHP ---
```php
<?php // Open PHP.
function yourtheme_register_sidebars() { // Register theme sidebars.
    register_sidebar( array( // Register a sidebar.
        'name' => __( 'Main Sidebar', 'your-textdomain' ), // Sidebar label.
        'id' => 'sidebar-main', // Sidebar ID.
        'before_widget' => '<aside class="widget">', // Opening widget wrapper.
        'after_widget' => '</aside>', // Closing widget wrapper.
        'before_title' => '<h3 class="widget-title">', // Opening widget title.
        'after_title' => '</h3>', // Closing widget title.
    ) ); // End the sidebar registration.
}
add_action( 'widgets_init', 'yourtheme_register_sidebars' ); // Hook the sidebar registration.
?>
```

=== Output a widget area ===

📄 TEMPLATE FILE: sidebar.php

--- SNIPPET ---
```php
<?php if ( is_active_sidebar( 'sidebar-main' ) ) { // Check if the sidebar has widgets.
    dynamic_sidebar( 'sidebar-main' ); // Output the registered sidebar widgets.
} ?>
```

--- BEFORE (static HTML) ---
```html
<aside class="sidebar">
  <div class="widget">
    <h3>Recent Articles</h3>
    <p>Updates from the studio blog.</p>
  </div>
</aside>
```

--- AFTER (WordPress PHP) ---
```php
<aside class="sidebar">
  <?php if ( is_active_sidebar( 'sidebar-main' ) ) { // Check if the sidebar has widgets.
      dynamic_sidebar( 'sidebar-main' ); // Output the registered sidebar widgets.
  } ?>
</aside>
```

=== Conditional sidebar check ===

📄 TEMPLATE FILE: sidebar.php

--- SNIPPET ---
```php
<?php if ( is_active_sidebar( 'sidebar-main' ) && ! is_page_template( 'full-width.php' ) ) { // Check if the sidebar should appear.
    get_sidebar(); // Load the sidebar template.
} ?>
```

--- BEFORE (static HTML) ---
```html
<aside class="sidebar">
  <p>Sidebar content appears in standard layouts.</p>
</aside>
```

--- AFTER (WordPress PHP) ---
```php
<?php if ( is_active_sidebar( 'sidebar-main' ) && ! is_page_template( 'full-width.php' ) ) { // Check if the sidebar should appear.
    get_sidebar(); // Load the sidebar template.
} ?>
```
