# Conditional Tags

=== Front page check ===

📄 TEMPLATE FILE: front-page.php

--- SNIPPET ---
```php
<?php if ( is_front_page() ) { // Check if the current page is the front page.
    echo '<section class="hero">Welcome home</section>'; // Output front-page-specific content.
} ?>
```

--- BEFORE (static HTML) ---
```html
<section class="hero">Welcome home</section>
```

--- AFTER (WordPress PHP) ---
```php
<?php if ( is_front_page() ) { // Check if the current page is the front page.
    echo '<section class="hero">Welcome home</section>'; // Output front-page-specific content.
} ?>
```

=== Single post check ===

📄 TEMPLATE FILE: single.php

--- SNIPPET ---
```php
<?php if ( is_single() ) { // Check if the current view is a single post.
    echo '<div class="single-post-layout">'; // Open a single-post wrapper.
} ?>
```

--- BEFORE (static HTML) ---
```html
<div class="single-post-layout">
  <article>Single article content</article>
</div>
```

--- AFTER (WordPress PHP) ---
```php
<?php if ( is_single() ) { // Check if the current view is a single post.
    echo '<div class="single-post-layout">'; // Open a single-post wrapper.
} ?>
```

=== Page check ===

📄 TEMPLATE FILE: page.php

--- SNIPPET ---
```php
<?php if ( is_page() ) { // Check if the current view is a page.
    echo '<div class="page-layout">'; // Open a page-specific wrapper.
} ?>
```

--- BEFORE (static HTML) ---
```html
<div class="page-layout">
  <h1>About us</h1>
</div>
```

--- AFTER (WordPress PHP) ---
```php
<?php if ( is_page() ) { // Check if the current view is a page.
    echo '<div class="page-layout">'; // Open a page-specific wrapper.
} ?>
```

=== Archive check ===

📄 TEMPLATE FILE: archive.php

--- SNIPPET ---
```php
<?php if ( is_archive() ) { // Check if the current view is an archive.
    echo '<header class="archive-header">Archive</header>'; // Output archive-specific markup.
} ?>
```

--- BEFORE (static HTML) ---
```html
<header class="archive-header">Archive</header>
```

--- AFTER (WordPress PHP) ---
```php
<?php if ( is_archive() ) { // Check if the current view is an archive.
    echo '<header class="archive-header">Archive</header>'; // Output archive-specific markup.
} ?>
```

=== Search results check ===

📄 TEMPLATE FILE: search.php

--- SNIPPET ---
```php
<?php if ( is_search() ) { // Check if the current view is a search results page.
    echo '<h1>Search Results</h1>'; // Output a search heading.
} ?>
```

--- BEFORE (static HTML) ---
```html
<h1>Search Results</h1>
```

--- AFTER (WordPress PHP) ---
```php
<?php if ( is_search() ) { // Check if the current view is a search results page.
    echo '<h1>Search Results</h1>'; // Output a search heading.
} ?>
```

=== 404 check ===

📄 TEMPLATE FILE: 404.php

--- SNIPPET ---
```php
<?php if ( is_404() ) { // Check if the current view is a 404 page.
    echo '<h1>Page not found</h1>'; // Output a 404 message.
} ?>
```

--- BEFORE (static HTML) ---
```html
<h1>Page not found</h1>
```

--- AFTER (WordPress PHP) ---
```php
<?php if ( is_404() ) { // Check if the current view is a 404 page.
    echo '<h1>Page not found</h1>'; // Output a 404 message.
} ?>
```

=== Logged-in user check ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<?php if ( is_user_logged_in() ) { // Check if the current user is logged in.
    echo '<p>Welcome back</p>'; // Output a logged-in message.
} ?>
```

--- BEFORE (static HTML) ---
```html
<p>Welcome back</p>
```

--- AFTER (WordPress PHP) ---
```php
<?php if ( is_user_logged_in() ) { // Check if the current user is logged in.
    echo '<p>Welcome back</p>'; // Output a logged-in message.
} ?>
```

=== WooCommerce page checks ===

📄 TEMPLATE FILE: archive-product.php

--- SNIPPET ---
```php
<?php if ( is_shop() || is_product_category() || is_cart() ) { // Check WooCommerce page types.
    echo '<div class="woocommerce-page">'; // Open the WooCommerce wrapper.
} ?>
```

--- BEFORE (static HTML) ---
```html
<div class="woocommerce-page">
  <h1>Shop</h1>
</div>
```

--- AFTER (WordPress PHP) ---
```php
<?php if ( is_shop() || is_product_category() || is_cart() ) { // Check WooCommerce page types.
    echo '<div class="woocommerce-page">'; // Open the WooCommerce wrapper.
} ?>
```
