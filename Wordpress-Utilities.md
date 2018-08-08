# Basic query
Simple query to get data from. You can append more arguments inline using **&** symbol like **&showposts=4**
```php
<?php 
    $my_query = new WP_Query('post_type=custom_post_type_slug&showposts=4');
    while ($my_query->have_posts()) : $my_query->the_post(); $do_not_duplicate = $post->ID; 
?>

... Custom Stuff ...

<?php 
    endwhile; 
?>
```

# Advanced query
Complete query to get data from. You can add more arguments in **$my_query_args** array.
```php
<?php 
    $my_query_args = array('post_type' => 'custom_post_type_slug',
			   'showposts' => 4);
    $my_query = new WP_Query($my_query_args);
    while ($my_query->have_posts()) : $my_query->the_post(); $do_not_duplicate = $post->ID; 
?>

... Custom Stuff ...

<?php 
    endwhile; 
?>
```

# Advanced query + paginated
Same query as above but enables pagination feature.
```php
<?php 
    global $paged;
    $my_query_current = $paged ? $paged : 1;
    $my_query_args = array('paged' 	=> $my_query_current,
			   'post_type'	=> 'custom_post_type_slug',
			   'showposts'	=> 4);
    $my_query = new WP_Query($my_query_args);
    while ($my_query->have_posts()) : $my_query->the_post(); $do_not_duplicate = $post->ID; 
?>

... Custom Stuff ...

<?php 
    endwhile; 
?>
```
**Note:** Don't use **&showposts** argument with this method: You have to add the instruction though **functions.php**. You can set the posts per page, order, etc...
```php
//Posts data based on content type
function custom_posts_per_page($query)
{
    if(!is_admin()){
        switch ($query->query_vars['post_type'])
        {
            case 'custom_post_type_slug':
                $query->query_vars['posts_per_page'] = 6;
                $query->query_vars['order'] = 'DESC';
                $query->query_vars['orderby'] = 'date';
                break;
        }
        return $query;
    }
}
add_filter( 'pre_get_posts', 'custom_posts_per_page' );
```