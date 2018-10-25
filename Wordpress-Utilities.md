# Basic query
Simple query to get data from a post or page. You can append more arguments inline using **&** symbol like **&variable=value**.
```php
<?php 
    $my_query = new WP_Query('post_type=custom_post_type_slug&showposts=4');
    while($my_query->have_posts()) : $my_query->the_post(); $do_not_duplicate = $post->ID; 
?>

... Custom Stuff ...

<?php 
    endwhile; 
?>
```

# Basic query + empty posts
If you want to add a place to show when there's no content _(posts)_ you need add the **_have_posts()_** conditional between the **_while_**. For example:
```php
<?php 
    $my_query = new WP_Query('post_type=custom_post_type_slug&showposts=4');
    if($my_query->have_posts()):
    while($my_query->have_posts()) : $my_query->the_post(); $do_not_duplicate = $post->ID; 
?>

... Custom Stuff ...

<?php 
    endwhile;
    else:
?>

... Empty Posts Stuff ...

<?php 
    endif;
?>
```

# Advanced query
Query to get data from a post or page. You can add more arguments in **$my_query_args** array.
```php
<?php 
    $my_query_args = array('post_type' => 'custom_post_type_slug',
			   'showposts' => 4);
    $my_query = new WP_Query($my_query_args);
    while($my_query->have_posts()) : $my_query->the_post(); $do_not_duplicate = $post->ID; 
?>

... Custom Stuff ...

<?php 
    endwhile; 
?>
```

# Advanced query + paged
Same query as above but enables pagination feature.
```php
<?php 
    global $paged;
    $my_query_page = $paged ? $paged : 1;
    $my_query_args = array('paged' 	=> $my_query_page,
			   'post_type'	=> 'custom_post_type_slug');
    $my_query = new WP_Query($my_query_args);
    while($my_query->have_posts()) : $my_query->the_post(); $do_not_duplicate = $post->ID; 
?>

... Custom Stuff ...

<?php 
    endwhile; 
?>

<?php
if($my_query->found_posts > $my_query->query_vars['posts_per_page'])
{
	$my_query_page_prev = get_pagenum_link(($my_query_page-1 > 0 ? $my_query_page-1 : 1));
	$my_query_page_next = get_pagenum_link(($my_query_page+1 <= $my_query->max_num_pages ? $my_query_page+1 : $my_query->max_num_pages));
	
	//Prev page
	echo '<a href="'.$my_query_page_prev.'">&laquo;</a>';
	//Current page
	for($num = 1; $num <= $my_query->max_num_pages; $num++)
	{
		echo '<a href="'.get_pagenum_link($num).'" class="'.($num == $my_query_page ? 'active' : '').'">'.$num.'</a>';
	}
	//Next page
	echo '<a href="'.$my_query_page_next.'">&raquo;</a>';
	
	wp_reset_postdata();
}
?>
```
**Note:** Don't use **&showposts** argument with this method. You have to add the options through **functions.php** to set the posts per page, order, etc...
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
add_filter('pre_get_posts', 'custom_posts_per_page');
```

# Single content
Code to get content from single posts or pages.
```php
<?php if(have_posts()) : while (have_posts()) : the_post(); ?>

... Custom Stuff ...

<?php endwhile; else: endif; ?>
```

# Content Stuff
The code snippets below are to use inside query posts or pages.

* **Post title**
```php
<?php echo get_the_title(); ?>
```
* **Post content**
```php
<?php echo get_the_content(); ?>
```
* **Post excerpt**
```php
<?php echo get_the_excerpt(); ?>
```
* **Date format**
```php
<?php echo get_the_time('d-m-Y'); ?>
```
* **Post permanent link**
```php
<?php echo get_permalink(); ?>
```
* **Post custom field**
```php
<?php echo get_post_field('custom_field_slug', $post->ID); ?>
```
* **Post custom field + Content filter**
```php
<?php echo apply_filters('the_content', get_post_field('custom_field_slug', $post->ID)); ?>
```
* **Use shortcode**
```php
<?php echo do_shortcode('[plugin_slug]'); ?>
```
* **Get the id by name**
```php
<?php echo get_id_by_name('slug'); ?>
```
* **Get post_type data (label, name, description, etc...)**
```php
<?php echo get_post_type_data('type', 'name'); ?>
```
* **Get taxonomy data (term_id, name, slug, etc...)**
```php
<?php echo get_taxonomy_data('type', 'taxonomy', 'id'); ?>
```
* **Featured image (thumbnail, medium, large, full)**
```php
<?php echo featuredImg($post->ID, 'size'); ?>
```
* **Featured image size (width, height)**
```php
<?php echo featuredImgSize($post->ID, 'property'); ?>
```
* **Featured image field (title, alt, etc...)**
```php
<?php echo featuredImgField($post->ID, 'image_field_slug'); ?>
```


# Site Stuff
The code snippets below are from main Wordpress data.

* **Home URL**
```php
<?php echo get_home_url(); ?>
```
* **Main URL**
```php
<?php echo get_bloginfo('url'); ?>
```
* **Template URL**
```php
<?php echo get_bloginfo('template_url'); ?>
```
* **Site language**
```php
<?php echo get_bloginfo('language'); ?>
```
* **Site title**
```php
<?php echo get_option('blogname'); ?>
```
* **Site description**
```php
<?php echo get_option('blogdescription'); ?>
```
* **Site author**
```php
<?php echo get_option('blogauthor'); ?>
```
* **Custom site keywords**
```php
<?php echo get_option('blogkeywords'); ?>
```
* **Custom site nav color**
```php
<?php echo get_option('blognavcolor'); ?>
```
* **Custom site nav color (Apple devices)**
```php
<?php echo get_option('blognavcolorapple'); ?>
```
* **Get custom sidebar**
```php
<?php get_sidebar('slug'); ?>
```

# Custom Sidebar
You have to add the sidebar through **functions.php** to create the sidebar.
```php
//Register widgets and sidebars
function custom_widgets_init()
{
	//Sidebar
	register_sidebar(array(
		'name'          => 'Sidebar Example',
		'id'            => 'example',
		'description'	=> 'An example sidebar.',  
		'before_widget' => '<div>',
		'after_widget'  => '</div>',
		'before_title'  => '<h2 class="rounded">',
		'after_title'   => '</h2>',
	));
}
add_action('widgets_init', 'custom_widgets_init');
```
**Note 1:** The next code is a sidebar template in the case you want to use custom code. It should be called **sidebar-example.php**:
```php
<?php dynamic_sidebar('sidebar-example'); ?>
<?php wp_reset_postdata(); //Use this in case of WP QUery usage ?>

... Custom Stuff ...
```

Basic code to share posts on social networks.
```html
<!-- Facebook Share -->
<a href="https://www.facebook.com/sharer.php?u=<?php echo get_permalink(); ?>">
	Share on Facebook
</a>
<!-- Twitter Share -->
<a href="https://twitter.com/intent/tweet?original_referer=<?php echo get_permalink(); ?>&text=<?php echo urlencode(get_the_title()); ?>&url=<?php echo get_permalink(); ?>&via=<?php echo get_option('blogname'); ?>">
	Share on Twitter
</a>
<!-- Google+ Share -->
<a href="https://plus.google.com/share?url=<?php echo get_permalink(); ?>">
	Share on Google+
</a>
<!-- Whatsapp Share -->
<a href="whatsapp://send?text=<?php echo urlencode(get_the_title()); ?> &raquo; <?php echo get_permalink(); ?>">
	Share on Whatsapp
</a>
```

# Custom taxonomy query + empty taxonomies
Basic code to get all taxonomy list.
```php
<?php
	$my_taxonomy_query = array(
				   'taxonomy'		=> 'custom_taxonomy_slug',
				   'order'		=> 'ASC',
				   'orderby'		=> 'title',
				   'show_count'		=> $show_count,
				   'pad_counts'		=> $pad_counts,
				   'hierarchical'	=> $hierarchical,
				   'title_li'		=> $title,
				   'hide_empty'		=> $empty
				   );

	$my_taxonomy_list = get_categories($my_taxonomy_query); 

	if($my_taxonomy_list):
		foreach($my_taxonomy_list as $my_taxonomy): 
		$tax_slug = $my_taxonomy->slug;
		$tax_name = $my_taxonomy->name;
		$tax_desc = $my_taxonomy->description;
		$tax_field = get_field('custom_field_slug', $my_taxonomy);
?>
		<!-- Item -->
		<a href="<?php echo get_bloginfo('url'); ?>/custom-page/<?php echo $tax_slug; ?>">
			<?php echo $tax_name; ?>
		</a>
		<!-- Item -->
<?php 
		endforeach;
	else:
?>

... Empty Taxonomy Stuff ...

<?php 
	endif;
?>
```

# Custom nav menu
Basic code to get a nav menu. First you have to add the main widget function to create one (in functions.php):
```php
//Register custom menus
function register_custom_menus()
{
	register_nav_menus(
		array(
			'header-menu'	=> __('Header Menu'),x
		)
	);
}
add_action('init', 'register_custom_menus');
```
Next you should create the menu in **Wordpress -> Apperance -> Menus**, create a menu name like _Main Menu_ and add their pages. After call it in your template like this:
```php
<?php
	//Menu parameters
	$mainMenuParams = array(
				'theme_location'	=> 'header-menu',
				'menu'            	=> 'menu-slug',
				'menu_class'      	=> 'menu',
				'menu_id'         	=> false,
				'container'       	=> 'div',
				'container_class' 	=> 'custom-header-menu',
				'container_id'    	=> false,
				'echo'            	=> false,
				'fallback_cb'     	=> 'wp_page_menu',
				'before'          	=> false,
				'after'           	=> false,
				'link_before'     	=> false,
				'link_after'      	=> false,
				'items_wrap'      	=> '%3$s',
				'depth'           	=> 0,
				'walker'          	=> false,
				);
	
	//Menu function
	$mainMenuGet = wp_nav_menu($mainMenuParams);

	//Menu ul and li replaced by div tags (optional)
	$mainMenuGet = preg_replace('/<ul|<li/', '<div', $mainMenuGet);
	$mainMenuGet = preg_replace('/<\/ul|<\/li/', '</div', $mainMenuGet);

	//Menu remove spaces between tags (optional)
	$mainMenuGet = preg_replace('/(\>)\s*(\<)/m', '$1$2', $mainMenuGet);
	
	//Show menu
	echo $mainMenuGet;
?>
```