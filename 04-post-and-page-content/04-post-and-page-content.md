# Post & Page Content

=== Post title ===

📄 TEMPLATE FILE: single.php

--- SNIPPET ---
```php
<h1><?php the_title(); // Output the current post title. ?></h1>
```

--- BEFORE (static HTML) ---
```html
<h1>How to Run a Calm Launch</h1>
```

--- AFTER (WordPress PHP) ---
```php
<h1><?php the_title(); // Output the current post title. ?></h1>
```

=== Post content ===

📄 TEMPLATE FILE: single.php

--- SNIPPET ---
```php
<div class="entry-content">
  <?php the_content(); // Output the current post content. ?>
</div>
```

--- BEFORE (static HTML) ---
```html
<div class="entry-content">
  <p>We planned a launch around clarity, pacing, and feedback.</p>
  <p>Every decision was documented and reviewed early.</p>
</div>
```

--- AFTER (WordPress PHP) ---
```php
<div class="entry-content">
  <?php the_content(); // Output the current post content. ?>
</div>
```

=== Post excerpt ===

📄 TEMPLATE FILE: template-parts/content.php

--- SNIPPET ---
```php
<p class="entry-excerpt"><?php the_excerpt(); // Output the current post excerpt. ?></p>
```

--- BEFORE (static HTML) ---
```html
<p class="entry-excerpt">We planned a calm launch with friendly onboarding and clear deadlines.</p>
```

--- AFTER (WordPress PHP) ---
```php
<p class="entry-excerpt"><?php the_excerpt(); // Output the current post excerpt. ?></p>
```

=== Post permalink ===

📄 TEMPLATE FILE: template-parts/content.php

--- SNIPPET ---
```php
<a href="<?php the_permalink(); // Output the current post permalink. ?>">Read more</a>
```

--- BEFORE (static HTML) ---
```html
<a href="/posts/how-to-run-a-calm-launch">Read more</a>
```

--- AFTER (WordPress PHP) ---
```php
<a href="<?php the_permalink(); // Output the current post permalink. ?>">Read more</a>
```

=== Featured image ===

📄 TEMPLATE FILE: single.php

--- SNIPPET ---
```php
<?php if ( has_post_thumbnail() ) { // Check if the post has a featured image.
    the_post_thumbnail( 'large', array( 'class' => 'featured-image' ) ); // Output the featured image.
} ?>
```

--- BEFORE (static HTML) ---
```html
<img src="/images/launch-planning.jpg" alt="Planning a calm launch" class="featured-image">
```

--- AFTER (WordPress PHP) ---
```php
<?php if ( has_post_thumbnail() ) { // Check if the post has a featured image.
    the_post_thumbnail( 'large', array( 'class' => 'featured-image' ) ); // Output the featured image.
} ?>
```

=== Post date ===

📄 TEMPLATE FILE: template-parts/content.php

--- SNIPPET ---
```php
<time datetime="<?php echo esc_attr( get_the_date( 'c' ) ); // Output the post date in ISO format. ?>"><?php echo esc_html( get_the_date() ); // Output the post date. ?></time>
```

--- BEFORE (static HTML) ---
```html
<time datetime="2026-06-18">June 18, 2026</time>
```

--- AFTER (WordPress PHP) ---
```php
<time datetime="<?php echo esc_attr( get_the_date( 'c' ) ); // Output the post date in ISO format. ?>"><?php echo esc_html( get_the_date() ); // Output the post date. ?></time>
```

=== Author name ===

📄 TEMPLATE FILE: template-parts/content.php

--- SNIPPET ---
```php
<span class="author"><?php the_author(); // Output the post author name. ?></span>
```

--- BEFORE (static HTML) ---
```html
<span class="author">Alicia Hart</span>
```

--- AFTER (WordPress PHP) ---
```php
<span class="author"><?php the_author(); // Output the post author name. ?></span>
```

=== Category list ===

📄 TEMPLATE FILE: template-parts/content.php

--- SNIPPET ---
```php
<p class="categories"><?php the_category( ', ' ); // Output the post category list. ?></p>
```

--- BEFORE (static HTML) ---
```html
<p class="categories">Strategy, Design</p>
```

--- AFTER (WordPress PHP) ---
```php
<p class="categories"><?php the_category( ', ' ); // Output the post category list. ?></p>
```

=== Tag list ===

📄 TEMPLATE FILE: template-parts/content.php

--- SNIPPET ---
```php
<?php the_tags( '<ul class="tags"><li>', '</li><li>', '</li></ul>' ); // Output the post tag list. ?>
```

--- BEFORE (static HTML) ---
```html
<ul class="tags">
  <li>launch</li>
  <li>planning</li>
</ul>
```

--- AFTER (WordPress PHP) ---
```php
<?php the_tags( '<ul class="tags"><li>', '</li><li>', '</li></ul>' ); // Output the post tag list. ?>
```

=== Edit post link ===

📄 TEMPLATE FILE: single.php

--- SNIPPET ---
```php
<?php edit_post_link( __( 'Edit this post', 'your-textdomain' ), '<p class="edit-link">', '</p>' ); // Output the edit link. ?>
```

--- BEFORE (static HTML) ---
```html
<p class="edit-link"><a href="/wp-admin/post.php?post=123">Edit this post</a></p>
```

--- AFTER (WordPress PHP) ---
```php
<?php edit_post_link( __( 'Edit this post', 'your-textdomain' ), '<p class="edit-link">', '</p>' ); // Output the edit link. ?>
```
