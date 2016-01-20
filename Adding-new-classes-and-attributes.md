Here's a handy function you can use to see all of your available attributes for filtering on a page by page basis.

```php
if( current_user_can('administrator') ) {
    add_action( 'wp_footer', 'bsg_list_genesis_attr_filters' );
}

function bsg_list_genesis_attr_filters() {
	global $wp_filter;
	$genesis_attr_filters = array();
	$output = '<ul>';
	foreach ( $wp_filter as $key => $val ) {
		if ( FALSE !== strpos( $key, 'genesis_attr' ) ) {
			$genesis_attr_filters[$key][] = var_export( $val, TRUE );
		}
	}
    foreach ( $genesis_attr_filters as $name => $attr_vals ) {
                   $name = str_replace("genesis_attr_","",$name);
		$output .= "<li>$name</li>";
	}
    print "$output</ul>";
}
```


## Example Output:

```php
head
body
site-header
site-title
site-description
header-widget-area
breadcrumb
breadcrumb-link-wrap
search-form
nav-primary
nav-secondary
nav-header
nav-link-wrap
nav-link
structural-wrap
content
taxonomy-archive-description
author-archive-description
cpt-archive-description
date-archive-description
blog-template-description
posts-page-description
entry
entry-image
entry-image-widget
entry-image-grid-loop
entry-author
entry-author-link
entry-author-name
entry-time
entry-modified-time
entry-title
entry-content
entry-meta-before-content
entry-meta-after-content
archive-pagination
entry-pagination
adjacent-entry-pagination
comments-pagination
entry-comments
comment
comment-author
comment-author-link
comment-time
comment-time-link
comment-content
author-box
sidebar-primary
sidebar-secondary
site-footer
site-inner
content-sidebar-wrap
nav-footer
jumbotron-header
widget
```