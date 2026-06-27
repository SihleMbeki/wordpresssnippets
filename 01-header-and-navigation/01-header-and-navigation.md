# Header & Navigation

=== wp_head() hook ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<?php // Open PHP.
if ( function_exists( 'wp_head' ) ) { // Check if the wp_head hook exists.
    wp_head(); // Output theme and plugin head markup.
}
?>
```

--- BEFORE (static HTML) ---
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Northstar Studio</title>
  <link rel="stylesheet" href="/css/site.css">
</head>
<body>
```

--- AFTER (WordPress PHP) ---
```php
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="<?php bloginfo( 'charset' ); // Output the site character set. ?>">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title><?php wp_title( '|', true, 'right' ); // Output the browser title. ?></title>
  <?php wp_head(); // Output head markup from themes and plugins. ?>
</head>
<body>
```

=== body_class() on body tag ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<body <?php body_class(); // Add body classes for the current page. ?>>
```

--- BEFORE (static HTML) ---
```html
<body>
  <div class="site-shell">
    <header class="site-header">...</header>
  </div>
</body>
```

--- AFTER (WordPress PHP) ---
```php
<body <?php body_class(); // Add page-specific body classes. ?>>
  <div class="site-shell">
    <header class="site-header">...</header>
  </div>
</body>
```

=== Site URL on logo ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<a href="<?php echo esc_url( home_url( '/' ) ); // Output the site home URL. ?>"><img src="/images/logo.svg" alt="<?php bloginfo( 'name' ); // Output the site name. ?>"></a>
```

--- BEFORE (static HTML) ---
```html
<a href="https://example.com">
  <img src="/images/logo.svg" alt="Northstar Studio">
</a>
```

--- AFTER (WordPress PHP) ---
```php
<a href="<?php echo esc_url( home_url( '/' ) ); // Output the site home URL. ?>">
  <img src="/images/logo.svg" alt="<?php bloginfo( 'name' ); // Output the site name. ?>">
</a>
```

=== Site name and tagline ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<h1><a href="<?php echo esc_url( home_url( '/' ) ); // Output the site home URL. ?>"><?php bloginfo( 'name' ); // Output the site name. ?></a></h1>
<p><?php bloginfo( 'description' ); // Output the site tagline. ?></p>
```

--- BEFORE (static HTML) ---
```html
<h1><a href="https://example.com">Northstar Studio</a></h1>
<p>Modern branding for ambitious founders.</p>
```

--- AFTER (WordPress PHP) ---
```php
<h1><a href="<?php echo esc_url( home_url( '/' ) ); // Output the site home URL. ?>"><?php bloginfo( 'name' ); // Output the site name. ?></a></h1>
<p><?php bloginfo( 'description' ); // Output the site tagline. ?></p>
```

=== Custom logo ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<?php // Open PHP.
if ( has_custom_logo() ) { // Check if a custom logo exists.
    the_custom_logo(); // Display the uploaded logo.
} else { // Fall back to text if no logo is set.
    echo '<a href="' . esc_url( home_url( '/' ) ) . '"><span>' . esc_html( get_bloginfo( 'name' ) ) . '</span></a>'; // Print a text fallback logo.
}
?>
```

--- BEFORE (static HTML) ---
```html
<a href="https://example.com" class="brand">
  <img src="/images/custom-logo.svg" alt="Northstar Studio">
</a>
```

--- AFTER (WordPress PHP) ---
```php
<a href="<?php echo esc_url( home_url( '/' ) ); // Output the site home URL. ?>" class="brand">
  <?php if ( has_custom_logo() ) { // Check if a custom logo exists.
      the_custom_logo(); // Display the uploaded logo.
  } else { // Fall back when no logo is set.
      echo '<span>' . esc_html( get_bloginfo( 'name' ) ) . '</span>'; // Print the site name as a fallback.
  } ?>
</a>
```

=== Primary navigation menu ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<?php // Open PHP.
wp_nav_menu( array( // Build a navigation menu.
    'theme_location' => 'primary', // Use the primary menu location.
    'container' => 'nav', // Wrap the output in a nav element.
    'container_class' => 'primary-nav', // Apply a class to the container.
    'menu_class' => 'menu', // Apply a class to the ul.
) ); // Output the menu.
?>
```

--- BEFORE (static HTML) ---
```html
<nav class="primary-nav">
  <ul class="menu">
    <li><a href="/about">About</a></li>
    <li><a href="/services">Services</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>
```

--- AFTER (WordPress PHP) ---
```php
<nav class="primary-nav">
  <?php wp_nav_menu( array( // Build a navigation menu.
      'theme_location' => 'primary', // Use the primary menu location.
      'container' => false, // Remove the default wrapper.
      'menu_class' => 'menu', // Apply a class to the ul.
  ) ); // Output the menu. ?>
</nav>
```

=== Secondary navigation menu ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<?php // Open PHP.
wp_nav_menu( array( // Build a secondary navigation menu.
    'theme_location' => 'secondary', // Use the secondary menu location.
    'container' => 'nav', // Wrap the output in a nav element.
    'container_class' => 'secondary-nav', // Apply a class to the container.
    'menu_class' => 'secondary-menu', // Apply a class to the ul.
) ); // Output the menu.
?>
```

--- BEFORE (static HTML) ---
```html
<nav class="secondary-nav">
  <ul class="secondary-menu">
    <li><a href="/blog">Blog</a></li>
    <li><a href="/careers">Careers</a></li>
    <li><a href="/privacy">Privacy</a></li>
  </ul>
</nav>
```

--- AFTER (WordPress PHP) ---
```php
<nav class="secondary-nav">
  <?php wp_nav_menu( array( // Build a secondary navigation menu.
      'theme_location' => 'secondary', // Use the secondary menu location.
      'container' => false, // Remove the default wrapper.
      'menu_class' => 'secondary-menu', // Apply a class to the ul.
  ) ); // Output the menu. ?>
</nav>
```

=== Mobile hamburger nav ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<button class="menu-toggle" aria-controls="mobile-menu" aria-expanded="false"> // Create the hamburger button.
  <span class="screen-reader-text"><?php esc_html_e( 'Toggle navigation', 'your-textdomain' ); // Output accessible toggle text. ?></span>
</button>
<nav id="mobile-menu" class="mobile-nav">
  <?php wp_nav_menu( array( // Build the mobile menu.
      'theme_location' => 'primary', // Use the primary menu location.
      'container' => false, // Remove the default wrapper.
      'menu_class' => 'mobile-menu', // Apply a class to the ul.
  ) ); // Output the menu. ?>
</nav>
```

--- BEFORE (static HTML) ---
```html
<button class="menu-toggle" aria-controls="mobile-menu" aria-expanded="false">
  <span class="screen-reader-text">Toggle navigation</span>
</button>
<nav id="mobile-menu" class="mobile-nav">
  <ul class="mobile-menu">
    <li><a href="/about">About</a></li>
    <li><a href="/services">Services</a></li>
  </ul>
</nav>
```

--- AFTER (WordPress PHP) ---
```php
<button class="menu-toggle" aria-controls="mobile-menu" aria-expanded="false"> // Create the hamburger button.
  <span class="screen-reader-text"><?php esc_html_e( 'Toggle navigation', 'your-textdomain' ); // Output accessible toggle text. ?></span>
</button>
<nav id="mobile-menu" class="mobile-nav">
  <?php wp_nav_menu( array( // Build the mobile menu.
      'theme_location' => 'primary', // Use the primary menu location.
      'container' => false, // Remove the default wrapper.
      'menu_class' => 'mobile-menu', // Apply a class to the ul.
  ) ); // Output the menu. ?>
</nav>
```

=== Copyright year ===

📄 TEMPLATE FILE: footer.php

--- SNIPPET ---
```php
<p class="copyright">© <?php echo esc_html( date( 'Y' ) ); // Output the current year. ?> <?php bloginfo( 'name' ); // Output the site name. ?></p>
```

--- BEFORE (static HTML) ---
```html
<p class="copyright">© 2024 Northstar Studio</p>
```

--- AFTER (WordPress PHP) ---
```php
<p class="copyright">© <?php echo esc_html( date( 'Y' ) ); // Output the current year. ?> <?php bloginfo( 'name' ); // Output the site name. ?></p>
```
