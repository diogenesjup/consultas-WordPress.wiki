<pre>



add_action( 'admin_menu', 'my_remove_menu_pages' );

  function my_remove_menu_pages() {
   
      global $current_user;
      get_currentuserinfo();
   

    if ( $current_user->user_login == 'nomedousuario' ) {

          //remove_menu_page('edit.php'); // Posts
          remove_menu_page('upload.php'); // Media
          remove_menu_page('link-manager.php'); // Links
          remove_menu_page('edit-comments.php'); // Comments
          //remove_menu_page('edit.php?post_type=page'); // Pages
          remove_menu_page('plugins.php'); // Plugins
          remove_menu_page('themes.php'); // Appearance
          remove_menu_page('users.php'); // Users
          remove_menu_page('tools.php'); // Tools
          remove_menu_page('options-general.php'); // Settings http://madefast.com.br/wp-admin/
          //remove_menu_page('profile.php'); // Perfil

          remove_menu_page('edit.php?post_type=team'); 


          remove_menu_page('edit.php?post_type=spucpt'); 
          remove_menu_page('edit.php?post_type=vc_grid_item');
          remove_menu_page('TS_VCSC_Extender');
          remove_menu_page('toplevel_page_TS_VCSC_Extender');

          remove_menu_page('edit.php?post_type=testimonial'); 
          remove_menu_page('edit.php?post_type=staticblocks'); 
          remove_menu_page('edit.php?post_type=etheme_portfolio'); 
          remove_menu_page('ot-theme-options'); 
          remove_menu_page('bsf-dashboard'); 
          remove_menu_page('acf'); 
          remove_menu_page('revslider'); 
          remove_menu_page('themepunch-google-fonts'); 
          //remove_menu_page('edit.php?post_type=notcias'); 
          remove_menu_page('edit.php?post_type=revendedores');
          remove_menu_page('edit.php?post_type=assistecnica'); 
          remove_menu_page('edit.php?post_type=vdeostuto'); 
          remove_menu_page('wpcf7_read_contact_forms'); 
          remove_menu_page('wpcf7'); 
          remove_menu_page('toplevel_page_wpcf7'); 
          remove_menu_page('admin.php?page=gf_edit_forms');
          remove_menu_page('gf_edit_forms');
          remove_menu_page('page=gf_edit_forms');
          remove_menu_page('admin.php?page=gf_edit_forms');

          remove_menu_page('edit.php?post_type=essential_grid');
          remove_menu_page('menu-posts-essential_grid');
          remove_menu_page('vc-general');
          remove_menu_page('toplevel_page_vc-general');
          remove_menu_page('Wordfence');
          remove_menu_page('toplevel_page_Wordfence');
          remove_menu_page('essential-grid');
          remove_menu_page('toplevel_page_essential-grid');


            //add_menu_page('Páginas','Páginas','cliente','edit.php?post_type=page','','',99);

            //add_menu_page( 'Portfolio', 'Portfolio', 'cliente', "edit.php?post_type=portfolio", '', '', 200);     

          //echo '<pre>'.print_r($GLOBALS['menu'], true).'</pre>';
      }


  }



function remove_acf_menu() {
    remove_menu_page('edit.php?post_type=acf');
  }
  add_action( 'admin_menu', 'remove_acf_menu', 999);






add_action('init', create_function('$a', "remove_action('init', 'wp_version_check');"), 2);
add_filter('pre_option_update_core', create_function('$a', "return null;"));
// Desativando notificações de atualizações dos PLUGINS
add_action('admin_menu', create_function('$a', "remove_action( 'load-plugins.php', 'wp_update_plugins' );"));
add_action('admin_init', create_function('$a', "remove_action( 'admin_init', 'wp_update_plugins' );"), 2);
add_action('init', create_function('$a', "remove_action( 'init', 'wp_update_plugins' );"), 2);
add_filter('pre_option_update_plugins', create_function('$a', "return null;"));
// Removendo menu de atualização da Admin Bar
function removeMenuAdminBar() {
    global $wp_admin_bar;
    $wp_admin_bar->remove_menu('updates');
}
add_action('wp_before_admin_bar_render', 'removeMenuAdminBar');
// Remove os menus desejados
function removeMenu() {
    global $menu, $submenu;
    unset($menu[65]); // Plugins
    unset($submenu['index.php'][10]); // Painel -> Atualização
}
add_action('admin_head', 'removeMenu');


</pre>