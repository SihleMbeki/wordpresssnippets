# Customizer API

=== Register section + setting + control ===

📄 TEMPLATE FILE: functions.php

--- SNIPPET ---
```php
<?php // Open PHP.
function yourtheme_customize_register( $wp_customize ) { // Register Customizer settings.
    $wp_customize->add_section( 'yourtheme_hero', array( // Add a Customizer section.
        'title' => __( 'Hero Settings', 'your-textdomain' ), // Section title.
    ) ); // End section.
    $wp_customize->add_setting( 'hero_heading', array( // Add a setting.
        'default' => __( 'Build with clarity', 'your-textdomain' ), // Default value.
        'sanitize_callback' => 'sanitize_text_field', // Sanitize the input.
    ) ); // End setting.
    $wp_customize->add_control( 'hero_heading', array( // Add a control.
        'label' => __( 'Hero Heading', 'your-textdomain' ), // Control label.
        'section' => 'yourtheme_hero', // Attach to the section.
        'type' => 'text', // Control type.
    ) ); // End control.
}
add_action( 'customize_register', 'yourtheme_customize_register' ); // Hook the Customizer registration.
?>
```

--- BEFORE (static HTML) ---
```html
<section class="hero">
  <h2>Build with clarity</h2>
</section>
```

--- AFTER (WordPress PHP) ---
```php
<section class="hero">
  <h2><?php echo esc_html( get_theme_mod( 'hero_heading', __( 'Build with clarity', 'your-textdomain' ) ) ); // Output the Customizer value. ?></h2>
</section>
```

--- FUNCTIONS.PHP ---
```php
<?php // Open PHP.
function yourtheme_customize_register( $wp_customize ) { // Register Customizer settings.
    $wp_customize->add_section( 'yourtheme_hero', array( // Add a Customizer section.
        'title' => __( 'Hero Settings', 'your-textdomain' ), // Section title.
    ) ); // End section.
    $wp_customize->add_setting( 'hero_heading', array( // Add a setting.
        'default' => __( 'Build with clarity', 'your-textdomain' ), // Default value.
        'sanitize_callback' => 'sanitize_text_field', // Sanitize the input.
    ) ); // End setting.
    $wp_customize->add_control( 'hero_heading', array( // Add a control.
        'label' => __( 'Hero Heading', 'your-textdomain' ), // Control label.
        'section' => 'yourtheme_hero', // Attach to the section.
        'type' => 'text', // Control type.
    ) ); // End control.
}
add_action( 'customize_register', 'yourtheme_customize_register' ); // Hook the Customizer registration.
?>
```

=== Output customizer value in template ===

📄 TEMPLATE FILE: front-page.php

--- SNIPPET ---
```php
<h2><?php echo esc_html( get_theme_mod( 'hero_heading', __( 'Build with clarity', 'your-textdomain' ) ) ); // Output the Customizer value. ?></h2>
```

--- BEFORE (static HTML) ---
```html
<h2>Build with clarity</h2>
```

--- AFTER (WordPress PHP) ---
```php
<h2><?php echo esc_html( get_theme_mod( 'hero_heading', __( 'Build with clarity', 'your-textdomain' ) ) ); // Output the Customizer value. ?></h2>
```
