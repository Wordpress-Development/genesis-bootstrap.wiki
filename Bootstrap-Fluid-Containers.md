By default the plugin uses Bootstrap `containers` classes on all page and post layouts. We've do this by filtering `genesis_structural_wrap` and swapping out the css `.wrap` class for `.container`. However, there are certain cases where you might want to use fluid layouts for sections. A [utility function](https://github.com/Wordpress-Development/genesis-bootstrap/blob/master/lib/utils.php#L7) is provided to let you easily make these changes.

Below are examples on how to swap `container` wraps for `fluid-container` wraps for sections that support it.


`menu-primary`

`add_filter( 'genesis_structural_wrap-menu-primary', 'tbg3_wrap_container_fluid', 99, 2);`

`menu-secondary`

`add_filter( 'genesis_structural_wrap-menu-secondary', 'tbg3_wrap_container_fluid', 99, 2);`

`footer`

`add_filter( 'genesis_structural_wrap-footer', 'tbg3_wrap_container_fluid', 99, 2);`

`jumbotron-inner`

`add_filter( 'genesis_structural_wrap-jumbotron-inner', 'tbg3_wrap_container_fluid', 99, 2);`

`site-inner`

`add_filter( 'genesis_structural_wrap-site-inner', 'tbg3_wrap_container_fluid', 99, 2);`

Or remove a wrap completely

`add_filter( 'genesis_structural_wrap-site-inner', '__return_empty_string' );`