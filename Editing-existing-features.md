## Editing attributes and presets
- Select the feature to edit from the map, and then from the drawer after confirming the details
- Press the ‘pencil’ button to start editing
- Edit attributes by adding new fields, removing existing tags, or introducing additional tags
- To change the preset of the feature, press the preset icon. Then follow steps similar to adding a new feature.
- Changing the preset of a feature that is part of a relation is currently not allowed.

![](https://user-images.githubusercontent.com/12634024/84068303-c136bd00-a996-11ea-9f52-3363ec5b036c.gif)

## Editing geometry of points
- To change the location of a point, press ‘Edit coordinates’. Move the crosshair to the desired location, and confirm by pressing the ‘tick’ button
- When done editing, press the ‘tick’ button, enter an optional changeset comment, and press save

![](https://user-images.githubusercontent.com/12634024/84176333-3665c900-aa4f-11ea-8c02-f0048cdecf10.gif)

## Editing geometry of lines and polygons
- Select a line or polygon
- In the feature detail screen, press 'Edit coordinates'. If the Edit coordinates button is not available it is because Observe currently doesn't support editing MultiPolygons and MultiLineStrings.
- Select any node to move, delete or merge. Or add new nodes.
- When done, press the 'tick' button to continue.

When editing members of a relation, a warning is presented to the user at all times. Deleting, merging, and changing the preset of a feature is not allowed when they are part of a relation.

![edit-way-polygon](https://user-images.githubusercontent.com/12634024/84199371-0b8d6c00-aa73-11ea-9f1f-a5e20d6d495c.gif)

### Adding a node
- In the edit way mode, new nodes can be added only to existing ways
- Move the crosshair to the desired way, and notice the snapping node 
- Snapping nodes are styled differently - if a new node is going to be created it's shown as a white circle. In case it's snapping to an existing node, it'll be a blue circle
- Press '+' to add a new node at that location

![add-node-way](https://user-images.githubusercontent.com/12634024/84179300-bd1ca500-aa53-11ea-98ad-5b8c73440e4b.gif)


### Moving a node
- In the edit way mode, select any node of the way 
- Move the crosshair to the desired location
- Press the 'Move' button to relocate the node
- The map will now render changes to the way as well as any other ways that the selected node is a member of

![move-way-node](https://user-images.githubusercontent.com/12634024/84179000-50090f80-aa53-11ea-986a-7f579879ffc3.gif)

### Deleting a node
- In the edit way mode, select any node of the way
- Press the 'Trash' button to delete this node from the way
- The map will render the changes to the way as well as any other ways shared by this node
- Note that a line with less than 2 nodes and a polygon with less than 3 nodes will be deleted 

![way-delete-node](https://user-images.githubusercontent.com/12634024/84179533-1d134b80-aa54-11ea-8282-72635505b53d.gif)

### Merging a node
- Merging allows to remove duplicates and snap one node over another. In most cases, merging would delete the source node
- In the edit way mode, select any node of the way
- Move the crosshair over the node to be merged to
- Snapping nodes are styled differently - if a new node is going to be created it's shown as a white circle. In case it's snapping to an existing node, it'll be a blue circle
- Press the 'Move' button to merge the nodes

![merge-way-nodes](https://user-images.githubusercontent.com/12634024/84202534-5066d200-aa76-11ea-8127-7fcd5e8c0fdc.gif)
