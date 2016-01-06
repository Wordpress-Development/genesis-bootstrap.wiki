By default the plugin uses Bootstrap `containers` classes on all page and post layouts. We've do this by filtering `genesis_structural_wrap` and swapping out the css `.wrap` class for `.container`. However, there are certain cases where you might want to use fluid layouts for sections. A [utility function](https://github.com/Wordpress-Development/genesis-bootstrap/blob/master/lib/utils.php#L7) is provided to let you easily make these changes.

###Examples on how to swap `container` wraps for `fluid-container` wraps:


**menu-primary**

```php
add_filter( 'genesis_structural_wrap-menu-primary', 'tbg3_wrap_container_fluid', 99, 2);
```

**menu-secondary**

```php
add_filter( 'genesis_structural_wrap-menu-secondary', 'tbg3_wrap_container_fluid', 99, 2);
```

**footer**

```php
add_filter( 'genesis_structural_wrap-footer', 'tbg3_wrap_container_fluid', 99, 2);
```

**jumbotron-inner**

```php
add_filter( 'genesis_structural_wrap-jumbotron-inner', 'tbg3_wrap_container_fluid', 99, 2);
```

**site-inner**

```php
add_filter( 'genesis_structural_wrap-site-inner', 'tbg3_wrap_container_fluid', 99, 2);
```

###Remove a wrap completely:

```php
add_filter( 'genesis_structural_wrap-site-inner', '__return_empty_string' );
```




__bsg_wrap_all_container_fluid();
Or use in functions.php :
function mytheme_return_full_wrap_pages(){
	if ( is_page('foo') ||  is_page('bar') {
		__bsg_wrap_all_container_fluid();
	}
}
add_action('genesis_before', 'mytheme_return_full_wrap_pages');




###Remove a wrap completely and make the layout full width:

```php
add_action( 'genesis_meta', 'bw_force_layout' );
function bw_force_layout() {
    if (is_home() || is_front_page()) {
      add_filter( 'genesis_pre_get_option_site_layout', '__genesis_return_full_width_content' ,11 );
      add_filter( 'genesis_structural_wrap-site-inner', '__genesis_return_fluid_container_wrap',99 ,2 );
    }
}
```


