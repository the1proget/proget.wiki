`$l1 = '';`
`$arguments=array(`
  `'orderby' => 'name',`
  `'order' => 'ASC'`
  `);`
`$categories=get_categories($arguments);`
  `foreach($categories as $category) {`
    `$l2 = mb_substr($category->name, 0, 1, 'utf-8');`
  `if ($l1 != $l2) {`
    `$l1 = $l2;`
  `echo "<h2>$l1</h2>";`
  `}`
  `echo  '<li><a href="' . get_category_link($category->term_id) . '">' . $category->name . '</a></li>';`
  `}`