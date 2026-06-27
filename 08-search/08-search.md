# Search

=== Search form ===

📄 TEMPLATE FILE: searchform.php

--- SNIPPET ---
```php
<?php // Open PHP.
get_search_form(); // Output the default search form.
?>
```

--- BEFORE (static HTML) ---
```html
<form role="search" action="/search">
  <input type="search" name="s" placeholder="Search the site">
  <button type="submit">Go</button>
</form>
```

--- AFTER (WordPress PHP) ---
```php
<?php get_search_form(); // Output the default search form. ?>
```

=== Search results loop ===

📄 TEMPLATE FILE: search.php

--- SNIPPET ---
```php
<?php // Open PHP.
if ( have_posts() ) { // Check if search results exist.
    while ( have_posts() ) { // Start the loop.
        the_post(); // Set up the current result.
        get_template_part( 'template-parts/content', 'search' ); // Load the search result content partial.
    }
} else { // Fall back when no results exist.
    echo '<p>No results found.</p>'; // Output a no-results message.
}
?>
```

--- BEFORE (static HTML) ---
```html
<section class="search-results">
  <article class="result">
    <h2>Result title</h2>
    <p>Result summary text.</p>
  </article>
</section>
```

--- AFTER (WordPress PHP) ---
```php
<section class="search-results">
  <?php if ( have_posts() ) { // Check if search results exist.
      while ( have_posts() ) { // Start the loop.
          the_post(); // Set up the current result.
          get_template_part( 'template-parts/content', 'search' ); // Load the search result content partial.
      }
  } else { // Fall back when no results exist.
      echo '<p>No results found.</p>'; // Output a no-results message.
  } ?>
</section>
```
