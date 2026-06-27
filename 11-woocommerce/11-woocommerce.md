# WooCommerce

=== Declare WooCommerce support ===

📄 TEMPLATE FILE: functions.php

--- SNIPPET ---
```php
<?php // Open PHP.
add_theme_support( 'woocommerce' ); // Enable basic WooCommerce theme support.
?>
```

--- BEFORE (static HTML) ---
```html
<div class="shop">
  <h1>Shop</h1>
  <p>Product cards and cart controls live here.</p>
</div>
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
add_theme_support( 'woocommerce' ); // Enable basic WooCommerce theme support.
?>
```

--- FUNCTIONS.PHP ---
```php
<?php // Open PHP.
add_theme_support( 'woocommerce' ); // Enable basic WooCommerce theme support.
?>
```

⚠️ REQUIRES: WooCommerce

=== Header mini cart ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<?php // Open PHP.
if ( function_exists( 'wc_get_cart_url' ) ) { // Check if WooCommerce is available.
    echo '<a class="mini-cart" href="' . esc_url( wc_get_cart_url() ) . '">'; // Output the cart link.
    echo '<span>' . WC()->cart->get_cart_contents_count() . '</span>'; // Output the item count.
    echo '</a>'; // Close the cart link.
}
?>
```

--- BEFORE (static HTML) ---
```html
<a class="mini-cart" href="/cart">
  <span>2</span>
</a>
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
if ( function_exists( 'wc_get_cart_url' ) ) { // Check if WooCommerce is available.
    echo '<a class="mini-cart" href="' . esc_url( wc_get_cart_url() ) . '">'; // Output the cart link.
    echo '<span>' . WC()->cart->get_cart_contents_count() . '</span>'; // Output the item count.
    echo '</a>'; // Close the cart link.
}
?>
```

⚠️ REQUIRES: WooCommerce

=== Shop page output ===

📄 TEMPLATE FILE: archive-product.php

--- SNIPPET ---
```php
<?php // Open PHP.
do_action( 'woocommerce_before_main_content' ); // Output WooCommerce content wrapper opening hooks.
woocommerce_content(); // Output the main shop content.
do_action( 'woocommerce_after_main_content' ); // Output WooCommerce content wrapper closing hooks.
?>
```

--- BEFORE (static HTML) ---
```html
<section class="shop-products">
  <article class="product-card">Product one</article>
  <article class="product-card">Product two</article>
</section>
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
do_action( 'woocommerce_before_main_content' ); // Output WooCommerce content wrapper opening hooks.
woocommerce_content(); // Output the main shop content.
do_action( 'woocommerce_after_main_content' ); // Output WooCommerce content wrapper closing hooks.
?>
```

⚠️ REQUIRES: WooCommerce

=== Featured products section ===

📄 TEMPLATE FILE: front-page.php

--- SNIPPET ---
```php
<?php // Open PHP.
echo do_shortcode( '[featured_products limit="4" columns="4"]' ); // Output a WooCommerce featured products shortcode.
?>
```

--- BEFORE (static HTML) ---
```html
<section class="featured-products">
  <article class="product-card">Featured item one</article>
  <article class="product-card">Featured item two</article>
</section>
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
echo do_shortcode( '[featured_products limit="4" columns="4"]' ); // Output a WooCommerce featured products shortcode.
?>
```

⚠️ REQUIRES: WooCommerce

=== Add to cart button ===

📄 TEMPLATE FILE: template-parts/content-product.php

--- SNIPPET ---
```php
<?php // Open PHP.
woocommerce_template_loop_add_to_cart(); // Output the add-to-cart button for a product loop.
?>
```

--- BEFORE (static HTML) ---
```html
<button type="button" class="add-to-cart">Add to cart</button>
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
woocommerce_template_loop_add_to_cart(); // Output the add-to-cart button for a product loop.
?>
```

⚠️ REQUIRES: WooCommerce

=== WooCommerce conditional wrapper ===

📄 TEMPLATE FILE: header.php

--- SNIPPET ---
```php
<?php // Open PHP.
if ( function_exists( 'is_woocommerce' ) && is_woocommerce() ) { // Check if the current page is WooCommerce.
    echo '<div class="woocommerce-layout">'; // Open the WooCommerce wrapper.
}
?>
```

--- BEFORE (static HTML) ---
```html
<div class="woocommerce-layout">
  <main>Shop content goes here.</main>
</div>
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
if ( function_exists( 'is_woocommerce' ) && is_woocommerce() ) { // Check if the current page is WooCommerce.
    echo '<div class="woocommerce-layout">'; // Open the WooCommerce wrapper.
}
?>
```

⚠️ REQUIRES: WooCommerce
