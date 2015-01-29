There are several options for how the menu can be used and displayed in the template.

    $ot_navigation = new Bootstrap_Navigation(array(
                    'nav_left' => 'false',
                    'nav_right' => 'false',
                    'inverse' => 'false',
                    'container' => 'false',
                    'sticky_top' => 'false',
                    'menu_location' => 'main',
                    'pos_right' => 'false',
           )
    );

## Options 

### nav_left (changed from brand) 
default: false

### nav_right (changed from search)
default: false

### inverse
default: false

### container
default: false

### sticky_top (changed from sticky)
default: false

### menu_location (changed from menuLocation)
default: main

### pos_right (changed from nav_right)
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
 

## Additional Hacks

### Center Menu

Add the following snippet to the child-theme -> style.css

    @media (min-width: 768px){
        .navbar-nav{
            margin: 0 auto;
            display: table;
            table-layout: fixed;
            float:none;
        }
    }