# Theme Setup (functions.php)

=== add_theme_support() block ===

📄 TEMPLATE FILE: functions.php

--- SNIPPET ---
```php
<?php // Open PHP.
add_theme_support( 'title-tag' ); // Enable automatic title tag support.
add_theme_support( 'post-thumbnails' ); // Enable featured image support.
add_theme_support( 'html5', array( 'search-form', 'comment-form', 'gallery', 'caption' ) ); // Enable HTML5 theme support.
?>
```

--- BEFORE (static HTML) ---
```html
<title>Northstar Studio</title>
<img src="/images/featured.jpg" alt="Featured work">
<form class="search-form">...</form>
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
add_theme_support( 'title-tag' ); // Enable automatic title tag support.
add_theme_support( 'post-thumbnails' ); // Enable featured image support.
add_theme_support( 'html5', array( 'search-form', 'comment-form', 'gallery', 'caption' ) ); // Enable HTML5 theme support.
?>
```

--- FUNCTIONS.PHP ---
```php
<?php // Open PHP.
add_theme_support( 'title-tag' ); // Enable automatic title tag support.
add_theme_support( 'post-thumbnails' ); // Enable featured image support.
add_theme_support( 'html5', array( 'search-form', 'comment-form', 'gallery', 'caption' ) ); // Enable HTML5 theme support.
?>
```

=== register_nav_menus() block ===

📄 TEMPLATE FILE: functions.php

--- SNIPPET ---
```php
<?php // Open PHP.
register_nav_menus( array( // Register navigation menu locations.
    'primary' => __( 'Primary Menu', 'your-textdomain' ), // Primary menu label.
    'secondary' => __( 'Secondary Menu', 'your-textdomain' ), // Secondary menu label.
    'footer' => __( 'Footer Menu', 'your-textdomain' ), // Footer menu label.
) ); // End the menu registration.
?>
```

--- BEFORE (static HTML) ---
```html
<nav>
  <ul>
    <li><a href="/about">About</a></li>
    <li><a href="/services">Services</a></li>
  </ul>
</nav>
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
register_nav_menus( array( // Register navigation menu locations.
    'primary' => __( 'Primary Menu', 'your-textdomain' ), // Primary menu label.
    'secondary' => __( 'Secondary Menu', 'your-textdomain' ), // Secondary menu label.
    'footer' => __( 'Footer Menu', 'your-textdomain' ), // Footer menu label.
) ); // End the menu registration.
?>
```

--- FUNCTIONS.PHP ---
```php
<?php // Open PHP.
register_nav_menus( array( // Register navigation menu locations.
    'primary' => __( 'Primary Menu', 'your-textdomain' ), // Primary menu label.
    'secondary' => __( 'Secondary Menu', 'your-textdomain' ), // Secondary menu label.
    'footer' => __( 'Footer Menu', 'your-textdomain' ), // Footer menu label.
) ); // End the menu registration.
?>
```

=== Enqueue main stylesheet ===

📄 TEMPLATE FILE: functions.php

--- SNIPPET ---
```php
<?php // Open PHP.
function yourtheme_enqueue_styles() { // Create a stylesheet enqueue function.
    wp_enqueue_style( 'yourtheme-style', get_stylesheet_uri(), array(), wp_get_theme()->get( 'Version' ) ); // Enqueue the main stylesheet.
}
add_action( 'wp_enqueue_scripts', 'yourtheme_enqueue_styles' ); // Hook the stylesheet into WordPress.
?>
```

--- BEFORE (static HTML) ---
```html
<link rel="stylesheet" href="/css/site.css">
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
function yourtheme_enqueue_styles() { // Create a stylesheet enqueue function.
    wp_enqueue_style( 'yourtheme-style', get_stylesheet_uri(), array(), wp_get_theme()->get( 'Version' ) ); // Enqueue the main stylesheet.
}
add_action( 'wp_enqueue_scripts', 'yourtheme_enqueue_styles' ); // Hook the stylesheet into WordPress.
?>
```

--- FUNCTIONS.PHP ---
```php
<?php // Open PHP.
function yourtheme_enqueue_styles() { // Create a stylesheet enqueue function.
    wp_enqueue_style( 'yourtheme-style', get_stylesheet_uri(), array(), wp_get_theme()->get( 'Version' ) ); // Enqueue the main stylesheet.
}
add_action( 'wp_enqueue_scripts', 'yourtheme_enqueue_styles' ); // Hook the stylesheet into WordPress.
?>
```

=== Enqueue JavaScript ===

📄 TEMPLATE FILE: functions.php

--- SNIPPET ---
```php
<?php // Open PHP.
function yourtheme_enqueue_scripts() { // Create a script enqueue function.
    wp_enqueue_script( 'yourtheme-script', get_template_directory_uri() . '/assets/js/site.js', array(), '1.0.0', true ); // Enqueue the JavaScript file.
}
add_action( 'wp_enqueue_scripts', 'yourtheme_enqueue_scripts' ); // Hook the script into WordPress.
?>
```

--- BEFORE (static HTML) ---
```html
<script src="/js/site.js"></script>
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
function yourtheme_enqueue_scripts() { // Create a script enqueue function.
    wp_enqueue_script( 'yourtheme-script', get_template_directory_uri() . '/assets/js/site.js', array(), '1.0.0', true ); // Enqueue the JavaScript file.
}
add_action( 'wp_enqueue_scripts', 'yourtheme_enqueue_scripts' ); // Hook the script into WordPress.
?>
```

--- FUNCTIONS.PHP ---
```php
<?php // Open PHP.
function yourtheme_enqueue_scripts() { // Create a script enqueue function.
    wp_enqueue_script( 'yourtheme-script', get_template_directory_uri() . '/assets/js/site.js', array(), '1.0.0', true ); // Enqueue the JavaScript file.
}
add_action( 'wp_enqueue_scripts', 'yourtheme_enqueue_scripts' ); // Hook the script into WordPress.
?>
```

=== Conditional script loading (WooCommerce only) ===

📄 TEMPLATE FILE: functions.php

--- SNIPPET ---
```php
<?php // Open PHP.
function yourtheme_enqueue_wc_scripts() { // Create a WooCommerce-specific script loader.
    if ( class_exists( 'WooCommerce' ) ) { // Check if WooCommerce is active.
        wp_enqueue_script( 'yourtheme-wc', get_template_directory_uri() . '/assets/js/wc.js', array(), '1.0.0', true ); // Enqueue the WooCommerce script.
    }
}
add_action( 'wp_enqueue_scripts', 'yourtheme_enqueue_wc_scripts' ); // Hook the script into WordPress.
?>
```

--- BEFORE (static HTML) ---
```html
<script src="/js/wc.js"></script>
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
function yourtheme_enqueue_wc_scripts() { // Create a WooCommerce-specific script loader.
    if ( class_exists( 'WooCommerce' ) ) { // Check if WooCommerce is active.
        wp_enqueue_script( 'yourtheme-wc', get_template_directory_uri() . '/assets/js/wc.js', array(), '1.0.0', true ); // Enqueue the WooCommerce script.
    }
}
add_action( 'wp_enqueue_scripts', 'yourtheme_enqueue_wc_scripts' ); // Hook the script into WordPress.
?>
```

--- FUNCTIONS.PHP ---
```php
<?php // Open PHP.
function yourtheme_enqueue_wc_scripts() { // Create a WooCommerce-specific script loader.
    if ( class_exists( 'WooCommerce' ) ) { // Check if WooCommerce is active.
        wp_enqueue_script( 'yourtheme-wc', get_template_directory_uri() . '/assets/js/wc.js', array(), '1.0.0', true ); // Enqueue the WooCommerce script.
    }
}
add_action( 'wp_enqueue_scripts', 'yourtheme_enqueue_wc_scripts' ); // Hook the script into WordPress.
?>
```

=== Register a Custom Post Type ===

📄 TEMPLATE FILE: functions.php

--- SNIPPET ---
```php
<?php // Open PHP.
function yourtheme_register_portfolio_cpt() { // Register a custom post type.
    register_post_type( 'portfolio', array( // Register the portfolio CPT.
        'labels' => array( // Provide labels.
            'name' => __( 'Portfolio', 'your-textdomain' ), // Plural label.
            'singular_name' => __( 'Portfolio Item', 'your-textdomain' ), // Singular label.
        ),
        'public' => true, // Make it public.
        'has_archive' => true, // Enable archive pages.
        'supports' => array( 'title', 'editor', 'thumbnail' ), // Enable core supports.
    ) ); // End the registration.
}
add_action( 'init', 'yourtheme_register_portfolio_cpt' ); // Hook the CPT into WordPress.
?>
```

--- BEFORE (static HTML) ---
```html
<section class="portfolio">
  <h2>Portfolio Item</h2>
  <p>Project summary content.</p>
</section>
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
function yourtheme_register_portfolio_cpt() { // Register a custom post type.
    register_post_type( 'portfolio', array( // Register the portfolio CPT.
        'labels' => array( // Provide labels.
            'name' => __( 'Portfolio', 'your-textdomain' ), // Plural label.
            'singular_name' => __( 'Portfolio Item', 'your-textdomain' ), // Singular label.
        ),
        'public' => true, // Make it public.
        'has_archive' => true, // Enable archive pages.
        'supports' => array( 'title', 'editor', 'thumbnail' ), // Enable core supports.
    ) ); // End the registration.
}
add_action( 'init', 'yourtheme_register_portfolio_cpt' ); // Hook the CPT into WordPress.
?>
```

--- FUNCTIONS.PHP ---
```php
<?php // Open PHP.
function yourtheme_register_portfolio_cpt() { // Register a custom post type.
    register_post_type( 'portfolio', array( // Register the portfolio CPT.
        'labels' => array( // Provide labels.
            'name' => __( 'Portfolio', 'your-textdomain' ), // Plural label.
            'singular_name' => __( 'Portfolio Item', 'your-textdomain' ), // Singular label.
        ),
        'public' => true, // Make it public.
        'has_archive' => true, // Enable archive pages.
        'supports' => array( 'title', 'editor', 'thumbnail' ), // Enable core supports.
    ) ); // End the registration.
}
add_action( 'init', 'yourtheme_register_portfolio_cpt' ); // Hook the CPT into WordPress.
?>
```

=== Register a Custom Taxonomy ===

📄 TEMPLATE FILE: functions.php

--- SNIPPET ---
```php
<?php // Open PHP.
function yourtheme_register_project_type_taxonomy() { // Register a custom taxonomy.
    register_taxonomy( 'project_type', array( 'portfolio' ), array( // Register the taxonomy for portfolio items.
        'hierarchical' => true, // Make it hierarchical like categories.
        'labels' => array( // Provide labels.
            'name' => __( 'Project Types', 'your-textdomain' ), // Plural label.
            'singular_name' => __( 'Project Type', 'your-textdomain' ), // Singular label.
        ),
        'show_ui' => true, // Show it in the admin UI.
        'show_admin_column' => true, // Show it in admin columns.
        'query_var' => true, // Enable query var support.
    ) ); // End the registration.
}
add_action( 'init', 'yourtheme_register_project_type_taxonomy' ); // Hook the taxonomy into WordPress.
?>
```

--- BEFORE (static HTML) ---
```html
<ul class="filters">
  <li>Branding</li>
  <li>Web</li>
  <li>Editorial</li>
</ul>
```

--- AFTER (WordPress PHP) ---
```php
<?php // Open PHP.
function yourtheme_register_project_type_taxonomy() { // Register a custom taxonomy.
    register_taxonomy( 'project_type', array( 'portfolio' ), array( // Register the taxonomy for portfolio items.
        'hierarchical' => true, // Make it hierarchical like categories.
        'labels' => array( // Provide labels.
            'name' => __( 'Project Types', 'your-textdomain' ), // Plural label.
            'singular_name' => __( 'Project Type', 'your-textdomain' ), // Singular label.
        ),
        'show_ui' => true, // Show it in the admin UI.
        'show_admin_column' => true, // Show it in admin columns.
        'query_var' => true, // Enable query var support.
    ) ); // End the registration.
}
add_action( 'init', 'yourtheme_register_project_type_taxonomy' ); // Hook the taxonomy into WordPress.
?>
```

--- FUNCTIONS.PHP ---
```php
<?php // Open PHP.
function yourtheme_register_project_type_taxonomy() { // Register a custom taxonomy.
    register_taxonomy( 'project_type', array( 'portfolio' ), array( // Register the taxonomy for portfolio items.
        'hierarchical' => true, // Make it hierarchical like categories.
        'labels' => array( // Provide labels.
            'name' => __( 'Project Types', 'your-textdomain' ), // Plural label.
            'singular_name' => __( 'Project Type', 'your-textdomain' ), // Singular label.
        ),
        'show_ui' => true, // Show it in the admin UI.
        'show_admin_column' => true, // Show it in admin columns.
        'query_var' => true, // Enable query var support.
    ) ); // End the registration.
}
add_action( 'init', 'yourtheme_register_project_type_taxonomy' ); // Hook the taxonomy into WordPress.
?>
```
