# Instructions

**To add a custom version of bootstrap simply drop the following function in your functions.php**

```php
function gb3_bootstrap_theme_override( $css_url ) {
  return 'https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css';
}
add_filter( 'bsg_css_url', 'gb3_bootstrap_theme_override' );
```

***



_Do you want to create your own theme? Visit [this link and follow the instructions to create a custom bootstrap theme](http://bootstrap-live-customizer.com/)._


There are hundreds of free themes on the internet you can instantly implement into **Bootstrap Genesis**. So if you don't feel like you can design your own or would rather include one that's already been made, I've included a few of the most popular free themes below. To use, simply _copy the theme url below_ that you want to use and _replace it with the one in the above function_.

```php
function gb3bchild_css_override( $css_url ) {
if ( is_front_page() ) {    
     $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/flatly/bootstrap.min.css';
} elseif ( is_page( 'Cerulean' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/cerulean/bootstrap.min.css';
} elseif ( is_page( 'Cosmo' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/cosmo/bootstrap.min.css';
} elseif ( is_page( 'Cyborg' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/cyborg/bootstrap.min.css';
} elseif ( is_page( 'Darkly' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/darkly/bootstrap.min.css';
} elseif ( is_page( 'Flatly' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/flatly/bootstrap.min.css';
} elseif ( is_page( 'Lumen' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/lumen/bootstrap.min.css';
} elseif ( is_page( 'Paper' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/paper/bootstrap.min.css';
} elseif ( is_page( 'Readable' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/readable/bootstrap.min.css';
} elseif ( is_page( 'Sandstone' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/sandstone/bootstrap.min.css';
} elseif ( is_page( 'Simplex' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/simplex/bootstrap.min.css';
} elseif ( is_page( 'Slate' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/slate/bootstrap.min.css';
} elseif ( is_page( 'Spacelab' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/spacelab/bootstrap.min.css';
} elseif ( is_page( 'Superhero' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/superhero/bootstrap.min.css';
} elseif ( is_page( 'United' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/united/bootstrap.min.css';
} elseif ( is_page( 'Yeti' ) ) {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/yeti/bootstrap.min.css';
} else {	
    $css_url = 'https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css';
}
  return $css_url;
}
add_filter( 'bsg_css_url', 'gb3bchild_css_override' );
```

### Cerulean
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/cerulean/bootstrap.min.css`

![Cerulean](http://bootswatch.com/cerulean/thumbnail.png)

***

### Cosmo
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/cosmo/bootstrap.min.css`

![Cerulean](http://bootswatch.com/cosmo/thumbnail.png)

***

### Cyborg
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/cyborg/bootstrap.min.css`

![Cerulean](http://bootswatch.com/cyborg/thumbnail.png)

***

### Darkly
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/darkly/bootstrap.min.css`

![Cerulean](http://bootswatch.com/darkly/thumbnail.png)

***

### Flatly
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/flatly/bootstrap.min.css`

![Cerulean](http://bootswatch.com/flatly/thumbnail.png)

***

### Lumen
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/lumen/bootstrap.min.css`

![Cerulean](http://bootswatch.com/lumen/thumbnail.png)

***

### Paper
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/paper/bootstrap.min.css`

![Cerulean](http://bootswatch.com/paper/thumbnail.png)

***

### Readable
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/readable/bootstrap.min.css`

![Cerulean](http://bootswatch.com/readable/thumbnail.png)

***

### Sandstone
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/sandstone/bootstrap.min.css`

![Cerulean](http://bootswatch.com/sandstone/thumbnail.png)

***

### Simplex
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/simplex/bootstrap.min.css`

![Cerulean](http://bootswatch.com/simplex/thumbnail.png)

***

### Slate
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/slate/bootstrap.min.css`

![Cerulean](http://bootswatch.com/slate/thumbnail.png)

***

### Spacelab
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/spacelab/bootstrap.min.css`

![Cerulean](http://bootswatch.com/spacelab/thumbnail.png)

***

### Superhero
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/superhero/bootstrap.min.css`

![Cerulean](http://bootswatch.com/superhero/thumbnail.png)

***

### United
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/united/bootstrap.min.css`

![Cerulean](http://bootswatch.com/cerulean/thumbnail.png)

***

### Yeti
`https://maxcdn.bootstrapcdn.com/bootswatch/3.3.5/yeti/bootstrap.min.css`

![Cerulean](http://bootswatch.com/cerulean/thumbnail.png)

***