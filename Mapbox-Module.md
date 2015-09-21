**Mapbox Module**

This module enables a user to add mapbox maps as a block. Install the module using admin/modules page.

It can be added to a node or a page in several ways. The two ways in which it has been used are. 

1) Using panels.  
2) Programmatically rendering the block.

**1) Using panels**

Use the panels module to first create a custom layout (with rows and custom regions). Create a new page using the custom layout and choose the EA Hub Mapbox block ( located under miscellaneous section ).

**Note:** You can also choose the block from the admin/structure/block menu, but you will have to make sure to restrict it to the nodes you want it appear on otherwise it will show up on the chosen region in every node/page.

**2) Programmatically**

Use this code to render the block programmatically. ( for eg in a template file )
``` 
$block = block_load('ea_hub_mapbox', 'eahub_maps');  
$render_array = _block_get_renderable_array(_block_render_blocks(array($block)));  
$output = drupal_render($render_array);  
print $output;
```

**Structure of the module**

The mapbox module will load all the external css and javascript required.  
The javscript file to configure and initialize the map is located in `ea_hub_mapbox/js/mapbox.js`.
The geocode JSON files are located in `ea_hub_mapbox/json/individuals.json` and `ea_hub_mapbox/json/groups.json`
These two files will have to be updated periodically as you add more users.