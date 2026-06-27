# The Loop

=== Standard post loop ===

📄 TEMPLATE FILE: index.php

--- SNIPPET ---
```php
<?php // Open PHP.
if ( have_posts() ) { // Check if there are posts to show.
    while ( have_posts() ) { // Start the loop.
        the_post(); // Set up the current post.
        get_template_part( 'template-parts/content', get_post_format() ); // Load the content template.
    }
} else { // Fall back when no posts are found.
    get_template_part( 'template-parts/content', 'none' ); // Load the no-results template.
}
?>
```

--- BEFORE (static HTML) ---
```html
<section class="posts">
  <article class="post">
    <h2>How We Built a Faster Website</h2>
    <p>We trimmed scripts, optimized images, and improved performance.</p>
  </article>
  <article class="post">
    <h2>Designing for Calm, Readable Interfaces</h2>
    <p>Good interfaces reduce friction and encourage action.</p>
  </article>
</section>
```

--- AFTER (WordPress PHP) ---
```php
<section class="posts">
  <?php if ( have_posts() ) { // Check if there are posts to show.
      while ( have_posts() ) { // Start the loop.
          the_post(); // Set up the current post.
          get_template_part( 'template-parts/content', get_post_format() ); // Load the content template.
      }
  } else { // Fall back when no posts are found.
      get_template_part( 'template-parts/content', 'none' ); // Load the no-results template.
  } ?>
</section>
```

=== Homepage custom query (latest N posts) ===

📄 TEMPLATE FILE: front-page.php

--- SNIPPET ---
```php
<?php // Open PHP.
$latest_posts = new WP_Query( array( // Create a custom query.
    'posts_per_page' => 6, // Show six posts.
    'post_status' => 'publish', // Only published posts.
) ); // End the query array.
if ( $latest_posts->have_posts() ) { // Check if posts exist.
    while ( $latest_posts->have_posts() ) { // Start the loop.
        $latest_posts->the_post(); // Set up the current post.
        get_template_part( 'template-parts/content', get_post_format() ); // Load the content template.
    }
    wp_reset_postdata(); // Restore the global post data.
}
?>
```

--- BEFORE (static HTML) ---
```html
<section class="latest-posts">
  <article class="post">
    <h2>Latest update one</h2>
    <p>We launched a new section for onboarding journeys.</p>
  </article>
  <article class="post">
    <h2>Latest update two</h2>
    <p>We shared a case study on accessibility improvements.</p>
  </article>
</section>
```

--- AFTER (WordPress PHP) ---
```php
<section class="latest-posts">
  <?php $latest_posts = new WP_Query( array( // Create a custom query.
      'posts_per_page' => 6, // Show six posts.
      'post_status' => 'publish', // Only published posts.
  ) ); // End the query array.
  if ( $latest_posts->have_posts() ) { // Check if posts exist.
      while ( $latest_posts->have_posts() ) { // Start the loop.
          $latest_posts->the_post(); // Set up the current post.
          get_template_part( 'template-parts/content', get_post_format() ); // Load the content template.
      }
      wp_reset_postdata(); // Restore the global post data.
  } ?>
</section>
```

=== Loop filtered by category ===

📄 TEMPLATE FILE: category.php

--- SNIPPET ---
```php
<?php // Open PHP.
$category_posts = new WP_Query( array( // Create a category-specific query.
    'cat' => 4, // Use category ID 4.
    'posts_per_page' => 3, // Show three posts.
) ); // End the query array.
if ( $category_posts->have_posts() ) { // Check if posts exist.
    while ( $category_posts->have_posts() ) { // Start the loop.
        $category_posts->the_post(); // Set up the current post.
        get_template_part( 'template-parts/content', get_post_format() ); // Load the content template.
    }
    wp_reset_postdata(); // Restore the global post data.
}
?>
```

--- BEFORE (static HTML) ---
```html
<section class="category-posts">
  <article class="post">
    <h2>Design systems for start-ups</h2>
    <p>We mapped a simple path to scale your interface library.</p>
  </article>
  <article class="post">
    <h2>Launching faster with reliable templates</h2>
    <p>Templates keep teams aligned and reduce revision loops.</p>
  </article>
</section>
```

--- AFTER (WordPress PHP) ---
```php
<section class="category-posts">
  <?php $category_posts = new WP_Query( array( // Create a category-specific query.
      'cat' => 4, // Use category ID 4.
      'posts_per_page' => 3, // Show three posts.
  ) ); // End the query array.
  if ( $category_posts->have_posts() ) { // Check if posts exist.
      while ( $category_posts->have_posts() ) { // Start the loop.
          $category_posts->the_post(); // Set up the current post.
          get_template_part( 'template-parts/content', get_post_format() ); // Load the content template.
      }
      wp_reset_postdata(); // Restore the global post data.
  } ?>
</section>
```

=== Custom Post Type loop ===

📄 TEMPLATE FILE: archive-portfolio.php

--- SNIPPET ---
```php
<?php // Open PHP.
$portfolio_posts = new WP_Query( array( // Create a query for a custom post type.
    'post_type' => 'portfolio', // Use the portfolio post type.
    'posts_per_page' => 6, // Show six items.
) ); // End the query array.
if ( $portfolio_posts->have_posts() ) { // Check if posts exist.
    while ( $portfolio_posts->have_posts() ) { // Start the loop.
        $portfolio_posts->the_post(); // Set up the current post.
        get_template_part( 'template-parts/content', 'portfolio' ); // Load a portfolio content template.
    }
    wp_reset_postdata(); // Restore the global post data.
}
?>
```

--- BEFORE (static HTML) ---
```html
<section class="portfolio-grid">
  <article class="portfolio-item">
    <h2>Studio Refresh</h2>
    <p>A visual system for a boutique creative agency.</p>
  </article>
  <article class="portfolio-item">
    <h2>Fintech Rebrand</h2>
    <p>A new interface language for a secure payments brand.</p>
  </article>
</section>
```

--- AFTER (WordPress PHP) ---
```php
<section class="portfolio-grid">
  <?php $portfolio_posts = new WP_Query( array( // Create a query for a custom post type.
      'post_type' => 'portfolio', // Use the portfolio post type.
      'posts_per_page' => 6, // Show six items.
  ) ); // End the query array.
  if ( $portfolio_posts->have_posts() ) { // Check if posts exist.
      while ( $portfolio_posts->have_posts() ) { // Start the loop.
          $portfolio_posts->the_post(); // Set up the current post.
          get_template_part( 'template-parts/content', 'portfolio' ); // Load a portfolio content template.
      }
      wp_reset_postdata(); // Restore the global post data.
  } ?>
</section>
```

=== Pagination ===

📄 TEMPLATE FILE: index.php

--- SNIPPET ---
```php
<?php // Open PHP.
the_posts_pagination( array( // Output numbered pagination.
    'mid_size' => 2, // Show two page links on each side.
    'prev_text' => __( 'Previous', 'your-textdomain' ), // Label for previous page.
    'next_text' => __( 'Next', 'your-textdomain' ), // Label for next page.
) ); // Output the pagination links.
?>
```

--- BEFORE (static HTML) ---
```html
<div class="pagination">
  <a href="/page/1">Previous</a>
  <a href="/page/2">Next</a>
</div>
```

--- AFTER (WordPress PHP) ---
```php
<div class="pagination">
  <?php the_posts_pagination( array( // Output numbered pagination.
      'mid_size' => 2, // Show two page links on each side.
      'prev_text' => __( 'Previous', 'your-textdomain' ), // Label for previous page.
      'next_text' => __( 'Next', 'your-textdomain' ), // Label for next page.
  ) ); // Output the pagination links. ?>
</div>
```

=== Previous / next post links ===

📄 TEMPLATE FILE: single.php

--- SNIPPET ---
```php
<?php // Open PHP.
the_post_navigation( array( // Output previous and next post links.
    'prev_text' => __( 'Previous article', 'your-textdomain' ), // Label for previous post.
    'next_text' => __( 'Next article', 'your-textdomain' ), // Label for next post.
) ); // Output the navigation links.
?>
```

--- BEFORE (static HTML) ---
```html
<nav class="post-nav">
  <a href="/post/older-article">Previous article</a>
  <a href="/post/newer-article">Next article</a>
</nav>
```

--- AFTER (WordPress PHP) ---
```php
<nav class="post-nav">
  <?php the_post_navigation( array( // Output previous and next post links.
      'prev_text' => __( 'Previous article', 'your-textdomain' ), // Label for previous post.
      'next_text' => __( 'Next article', 'your-textdomain' ), // Label for next post.
  ) ); // Output the navigation links. ?>
</nav>
```
