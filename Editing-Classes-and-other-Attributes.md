```php
add_filter( 'bsg-classes-to-add', 'hide_sidebar_on_xs_screen_size', 10, 3 );
function hide_sidebar_on_xs_screen_size( $classes, $context, $attr ) {
    if ( 'sidebar-primary' === $context ) {
        $classes[] = 'hidden-xs';
    }
return $classes;
}
```

```php
add_filter( 'bsg-add-class', 'hide_sidebar_on_xs_screen_size', 15, 3 );
function hide_sidebar_on_xs_screen_size( $classes, $context, $attr ) {
    if ( 'sidebar-primary' === $context ) {
        $classes[] = 'hidden-xs';
    }
return $classes;
}
```

```php
add_filter( 'genesis_attr_sidebar-primary', 'themeprefix_add_css_attr' );
function themeprefix_add_css_attr( $attributes ) {
	$attributes['class'] .= ' hidden-xs';
	return $attributes;
}
```


**Replace a Default Attribute **
```php
add_filter( 'genesis_attr_sidebar-primary', 'themeprefix_primary_nav_id' );
function themeprefix_primary_nav_id( $attributes ) {
 $attributes['id'] = 'new-sidebar';
 return $attributes;
}
```