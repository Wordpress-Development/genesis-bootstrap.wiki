
```php
function child_gb3_register_sidebar_defaults( $defaults ) {
	$defaults['before_widget'] = '<section id="%1$s" class="well widget %2$s"><div class="widget-wrap">';
	$defaults['after_widget'] = '</div></section>';
	return $defaults;
}
add_filter( 'genesis_register_widget_area_defaults', 'child_gb3_register_sidebar_defaults');

```