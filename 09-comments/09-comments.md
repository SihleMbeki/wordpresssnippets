# Comments

=== Comments template ===

📄 TEMPLATE FILE: single.php

--- SNIPPET ---
```php
<?php if ( comments_open() || get_comments_number() ) { // Check if comments are enabled or present.
    comments_template(); // Load the comments template.
} ?>
```

--- BEFORE (static HTML) ---
```html
<section class="comments">
  <h3>Comments</h3>
  <div class="comment">This article is great.</div>
</section>
```

--- AFTER (WordPress PHP) ---
```php
<?php if ( comments_open() || get_comments_number() ) { // Check if comments are enabled or present.
    comments_template(); // Load the comments template.
} ?>
```

=== Comment form ===

📄 TEMPLATE FILE: single.php

--- SNIPPET ---
```php
<?php comment_form(); // Output the WordPress comment form. ?>
```

--- BEFORE (static HTML) ---
```html
<form class="comment-form">
  <textarea name="comment"></textarea>
  <button type="submit">Post Comment</button>
</form>
```

--- AFTER (WordPress PHP) ---
```php
<?php comment_form(); // Output the WordPress comment form. ?>
```
