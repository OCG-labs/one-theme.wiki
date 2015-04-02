# Navigation Options 

### Standard Call
(Located in child header.php)  
 
    <?php $ot_navigation = new Bootstrap_Navigation();
        $ot_navigation->menu_output();
    ?>

### Call With Arguments 

    args = array(
        'nav_left' => false,
        'nav_right' => false,
        'inverse' => false,
        'container' => false,
        'sticky_top' => false,
        'menu_location' => 'main',
        'pos_right' => false,
    );
    <?php $ot_navigation = new Bootstrap_Navigation($args);
        $ot_navigation->menu_output();
    ?>

    
 