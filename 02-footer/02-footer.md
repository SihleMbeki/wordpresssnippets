# Footer

=== wp_footer() hook ===

📄 TEMPLATE FILE: footer.php

--- SNIPPET ---
```php
<?php // Open PHP.
wp_footer(); // Output footer markup from themes and plugins.
?>
```

--- BEFORE (static HTML) ---
```html
<footer class="site-footer">
  <p>© 2024 Northstar Studio</p>
</footer>
```

--- AFTER (WordPress PHP) ---
```php
<footer class="site-footer">
  <p>© <?php echo esc_html( date( 'Y' ) ); // Output the current year. ?> <?php bloginfo( 'name' ); // Output the site name. ?></p>
  <?php wp_footer(); // Output footer markup from themes and plugins. ?>
</footer>
```

=== Footer widget columns ===

📄 TEMPLATE FILE: footer.php

--- SNIPPET ---
```php
<?php // Open PHP.
if ( is_active_sidebar( 'footer-1' ) || is_active_sidebar( 'footer-2' ) || is_active_sidebar( 'footer-3' ) ) { // Check if any footer widget areas are active.
    echo '<div class="footer-widgets">'; // Open the footer widget wrapper.
    if ( is_active_sidebar( 'footer-1' ) ) { // Check the first column.
        dynamic_sidebar( 'footer-1' ); // Output the first footer widget area.
    }
    if ( is_active_sidebar( 'footer-2' ) ) { // Check the second column.
        dynamic_sidebar( 'footer-2' ); // Output the second footer widget area.
    }
    if ( is_active_sidebar( 'footer-3' ) ) { // Check the third column.
        dynamic_sidebar( 'footer-3' ); // Output the third footer widget area.
    }
    echo '</div>'; // Close the footer widget wrapper.
}
?>
```

--- BEFORE (static HTML) ---
```html
<div class="footer-widgets">
  <div class="footer-col">
    <h3>About</h3>
    <p>We build modern websites for growing brands.</p>
  </div>
  <div class="footer-col">
    <h3>Contact</h3>
    <p>hello@northstarstudio.com</p>
  </div>
  <div class="footer-col">
    <h3>Follow</h3>
    <p>Instagram, LinkedIn, Dribbble</p>
  </div>
</div>
```

--- AFTER (WordPress PHP) ---
```php
<div class="footer-widgets">
  <?php if ( is_active_sidebar( 'footer-1' ) ) { // Check the first footer widget area.
      dynamic_sidebar( 'footer-1' ); // Output the first footer widget area.
  } ?>
  <?php if ( is_active_sidebar( 'footer-2' ) ) { // Check the second footer widget area.
      dynamic_sidebar( 'footer-2' ); // Output the second footer widget area.
  } ?>
  <?php if ( is_active_sidebar( 'footer-3' ) ) { // Check the third footer widget area.
      dynamic_sidebar( 'footer-3' ); // Output the third footer widget area.
  } ?>
</div>
```

=== Footer navigation menu ===

📄 TEMPLATE FILE: footer.php

--- SNIPPET ---
```php
<nav class="footer-nav">
  <?php wp_nav_menu( array( // Build the footer navigation.
      'theme_location' => 'footer', // Use the footer menu location.
      'container' => false, // Remove the default wrapper.
      'menu_class' => 'footer-menu', // Apply a class to the ul.
  ) ); // Output the footer menu. ?>
</nav>
```

--- BEFORE (static HTML) ---
```html
<nav class="footer-nav">
  <ul class="footer-menu">
    <li><a href="/terms">Terms</a></li>
    <li><a href="/privacy">Privacy</a></li>
    <li><a href="/sitemap">Sitemap</a></li>
  </ul>
</nav>
```

--- AFTER (WordPress PHP) ---
```php
<nav class="footer-nav">
  <?php wp_nav_menu( array( // Build the footer navigation.
      'theme_location' => 'footer', // Use the footer menu location.
      'container' => false, // Remove the default wrapper.
      'menu_class' => 'footer-menu', // Apply a class to the ul.
  ) ); // Output the footer menu. ?>
</nav>
```
