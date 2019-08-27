
<b>Options > Application > Map and Scene</b>

* Set Basemap to "None" for faster display
* Uncheck "Make newly added layers visible by default"
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/arcpro/map_scene_options.JPG)

<b>Options > Application > Raster and Imagery </b>

* Set the Maximum number of unique values to display with the highest number possible.
* Set the "Proxy files" local to to the computer

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/arcpro/raster_proxy_setting2.PNG)

<b>Options > Application > Display</b>

*  Set the local cache...locally on computer instead of a server. 
*  Periodically clear the cache.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/arcpro/local_cache.PNG)

<b>Customize Quick Access Toolbar</b>

* Click the down arrow at top left and add tools for quick access to'Quick Access Toolbar.'

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/arcpro/customize_quick_access_toolbar.PNG)

<b>Editing Tips: </b>
<ul>
<li> Split Tool: Check the box "Allow splitting without a selection." Then, do the cut without selecting. </li>
     <dd> o Currently, there is NO Cut Polygon tool, like ArcMap has. 

[The Work Around](https://community.esri.com/thread/238925-why-is-finish-part-grayed-out-while-editing-in-arcgis-pro) 

Essentially, have a line feature class in your editing session. Draw the line in that feature class . Use 'Finish Part' if multiple lines need added. Then, click 'Finish'. > Click on 'Split' tool in 'Edit' tab > Click on 'By Feature' tab > The lines should still be selected > Click on 'Target Features' tab > Select the polygon that needs the split > Click on the 'Split' button > The polygons should have Split </dd>
<li> Reshape Tool: Check the box "Allow reshaping without a selection." Then, do the reshaping without selecting.</li>
<li>Verify that soils is the only editable (click on the pencil) layer in Contents. </li>
 <dd> Right click on the feature class > Click on 'Make this the only editable layer' </dd>
<li> Verify snapping is checked on.</li>
</ul>

<b>Additional Resources: </b>
* [ArcGIS Pro YouTube](https://www.youtube.com/playlist?list=PLUGXHxi9WMNJ-CsJyfqwCYGQcdd89_8AR)

