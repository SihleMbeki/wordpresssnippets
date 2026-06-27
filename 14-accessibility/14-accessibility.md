# Accessibility

=== Skip-to-content link ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<a class="skip-link" href="#primary-content"><?php esc_html_e( 'Skip to content', 'your-textdomain' ); // Output the skip link label. ?></a>
```

--- BEFORE (static HTML) ---
```html
<a class="skip-link" href="#content">Skip to content</a>
```

--- AFTER (WordPress PHP) ---
```php
<a class="skip-link" href="#primary-content"><?php esc_html_e( 'Skip to content', 'your-textdomain' ); // Output the skip link label. ?></a>
```

=== ARIA landmark roles on layout elements ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<header role="banner"> // Mark the header as a banner landmark.
  <nav role="navigation" aria-label="<?php esc_attr_e( 'Primary', 'your-textdomain' ); // Output accessible nav label. ?>"> // Mark the navigation as a landmark.
    <?php wp_nav_menu( array( 'theme_location' => 'primary', 'container' => false ) ); // Output the menu. ?>
  </nav>
</header>
<main id="primary-content" role="main"> // Mark the main content as the main landmark.
  <?php the_content(); // Output the content. ?>
</main>
<footer role="contentinfo"> // Mark the footer as a contentinfo landmark.
  <?php wp_footer(); // Output footer markup. ?>
</footer>
```

--- BEFORE (static HTML) ---
```html
<header>
  <nav>
    <ul>
      <li><a href="/about">About</a></li>
    </ul>
  </nav>
</header>
<main>Content goes here.</main>
<footer>Footer details.</footer>
```

--- AFTER (WordPress PHP) ---
```php
<header role="banner"> // Mark the header as a banner landmark.
  <nav role="navigation" aria-label="<?php esc_attr_e( 'Primary', 'your-textdomain' ); // Output accessible nav label. ?>"> // Mark the navigation as a landmark.
    <?php wp_nav_menu( array( 'theme_location' => 'primary', 'container' => false ) ); // Output the menu. ?>
  </nav>
</header>
<main id="primary-content" role="main"> // Mark the main content as the main landmark.
  <?php the_content(); // Output the content. ?>
</main>
<footer role="contentinfo"> // Mark the footer as a contentinfo landmark.
  <?php wp_footer(); // Output footer markup. ?>
</footer>
```
