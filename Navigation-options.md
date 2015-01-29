**At this time this enhanced menu is only part of the dev release**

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

Left "brand" area of menu this has the **nav_left** hook in it. See below on how to hook into it. 

### nav_right (changed from search)
default: false

Right area of menu this has the **nav_right** hook in it. See below on how to hook into it. 

### inverse
default: false

Sets the menu to use *Bootstrap's* default inverse menu styling. See <http://getbootstrap.com/components/#navbar-inverted>
 
### container
default: false

Adds container inside the \<nav\>\</nav\>

### sticky_top (changed from sticky)
default: false

Sets menu to stick to top of page <http://getbootstrap.com/components/#navbar-fixed-top>

### menu_location (changed from menuLocation)
default: main

### pos_right (changed from nav_right)
default: false

Aligns the navbar to right hand side of the container.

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