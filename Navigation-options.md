There are several options for how the menu can be used and displayed in the template.

    $ot_navigation = new Bootstrap_Navigation(array(
                    'brand' => 'false',
                    'search' => 'false',
                    'inverse' => 'false',
                    'container' => 'false',
                    'sticky' => 'false',
                    'menuLocation' => 'main',
                    'nav_right' => 'false',
           )
    );

## Options 
default: false

### brand 
default: false

### search
default: false

### inverse
default: false

### container
default: false

### sticky
default: false

### menuLocation
default: main

### nav_right
default: false

## Actions

### navbar_brand Action Hook

    add_action('navbar_brand', 'add_brand_to_nav', 1);
        function add_brand_to_nav() {
            $hurl = home_url('/');
            $blog_title = get_bloginfo('name');
            $img = IMAGES.'/logo_rexton.png';

           echo '<a id="brand" class="navbar-brand" href="'.$hurl.'"><img style="margin-top:-10px" src="'.$img.'">      </a>';
    }

### navbar_right Action Hook

    add_action('navbar_right', 'add_btn_nav_right', 1);
        function add_btn_nav_right() {
            echo '<div class="navbar-right"><a class="btn btn-success navbar-btn" href="/talk-with-us/">Talk With  Us</a></div>';
    }
 