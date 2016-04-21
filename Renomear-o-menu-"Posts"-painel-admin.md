<pre>

function revcon_change_post_label() {
    global $menu;
    global $submenu;
    $menu[5][0] = 'Produtos';
    $submenu['edit.php'][5][0] = 'Produtos';
    $submenu['edit.php'][10][0] = 'Adicionar Produto';
    $submenu['edit.php'][16][0] = 'Produtos Tags';
    echo '';
}
function revcon_change_post_object() {
    global $wp_post_types;
    $labels = &$wp_post_types['post']->labels;
    $labels->name = 'Produtos';
    $labels->singular_name = 'Produtos';
    $labels->add_new = 'Adicionar Produto';
    $labels->add_new_item = 'Adicionar Produto';
    $labels->edit_item = 'Editar Produto';
    $labels->new_item = 'Produto';
    $labels->view_item = 'Ver Produto';
    $labels->search_items = 'Procurar Produto';
    $labels->not_found = 'Nenhum Produto :(';
    $labels->not_found_in_trash = 'Nenhum Produto :(';
    $labels->all_items = 'Todos os Produtos';
    $labels->menu_name = 'Produtos';
    $labels->name_admin_bar = 'Produtos';
}
 
add_action( 'admin_menu', 'revcon_change_post_label' );
add_action( 'init', 'revcon_change_post_object' );

</pre>