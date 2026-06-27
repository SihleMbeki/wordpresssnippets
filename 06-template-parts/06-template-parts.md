# Template Parts

=== get_header() / get_footer() / get_sidebar() ===

📄 TEMPLATE FILE: page.php

--- SNIPPET ---
```php
<?php // Open PHP.
get_header(); // Load the header template.
?>
<main class="site-main">
  <?php the_content(); // Output the page content. ?>
</main>
<?php get_sidebar(); // Load the sidebar template.
get_footer(); // Load the footer template.
?>
```

--- BEFORE (static HTML) ---
```html
<header>...</header>
<main>...</main>
<aside>...</aside>
<footer>...</footer>
```

--- AFTER (WordPress PHP) ---
```php
<?php get_header(); // Load the header template. ?>
<main class="site-main">
  <?php the_content(); // Output the page content. ?>
</main>
<?php get_sidebar(); // Load the sidebar template.
get_footer(); // Load the footer template. ?>
```

=== get_template_part() basic usage ===

📄 TEMPLATE FILE: index.php

--- SNIPPET ---
```php
<?php get_template_part( 'template-parts/content' ); // Load the main content partial. ?>
```

--- BEFORE (static HTML) ---
```html
<section class="entry">
  <h2>Article title</h2>
  <p>Article summary text.</p>
</section>
```

--- AFTER (WordPress PHP) ---
```php
<?php get_template_part( 'template-parts/content' ); // Load the main content partial. ?>
```

=== get_template_part() with dynamic post format ===

📄 TEMPLATE FILE: index.php

--- SNIPPET ---
```php
<?php get_template_part( 'template-parts/content', get_post_format() ); // Load a content partial based on the post format. ?>
```

--- BEFORE (static HTML) ---
```html
<section class="entry entry-video">
  <h2>Video article</h2>
  <p>This layout differs from standard posts.</p>
</section>
```

--- AFTER (WordPress PHP) ---
```php
<?php get_template_part( 'template-parts/content', get_post_format() ); // Load a content partial based on the post format. ?>
```
