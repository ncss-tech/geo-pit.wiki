Compiled by Kevin Godsey 

# **Table of Contents**

<div align="left"><a href="#C1">1.	Major Changes </a></div>
<div align="left"><a href="#C2">2.	Changes Based on Use</a></div>
<div align="left"><a href="#C3">3.	General Use Tips</a></div>
<div align="left"><a href="#C4">4.	Summary list of best practices for ArcMap</a></div>
<div align="left"><a href="#C5">5.	Other New Functions</a></div>

<div align="center"><h3 id="C1">Major Changes </h3></div>
<p>
<b>Adjustments to ArcCatalog Settings </b>
</p>
<b>Change your home folder in ArcMap/Catalog view. </b>(Not Arc Catalog).
<p>
Redirect your home folder through the Catalog Window Options in ArcMap. Click the button on the top right corner of the Catalog Window and then click the ‘Home Folder’ tab. Set the location for your Home Folder by typing C:\workspace.  If the folder does not exist ArcMap will ask if you want to create it, click Yes. </p>
<p>

<b>Copy the Default.gdb </b> to the C:\workspace folder in file explorer.  </b>
<li> Copy the default database in your documents folder and paste it twice into the C:\workspace and rename the two databases as ‘Default’ and ‘scratch’.</li>
<li> Redirect the workspace in Geoprocessing >> Environments (see below).</li>
</p>

<p>
<b>Local Cache</b>: Also move the Local Caches folder to the C:\workspace folder.
<li> Redirect the cache path to that folder in the ArcMap options (see below).</li>

 ![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/environement_setting_workspace.jpg)
</p>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcmap_catalog_options.jpg)

Like the Home Folder path –
If you have MXDs from before updating the Catalog Home Folder Path Setting, you may need to double-check the Map Document Properties of your MXD to make sure their Default database is pointed at the new Default you have configured. Otherwise, the MXD will keep going out to the network for some (many/all) things.

For any given MXD, when open, it is found under File  Map Document Properties  Default Geodatabase

After changing it, you need to save/close/re-open the MXD for it to actually take effect.


<b>Changes to Window</b>

<b>Remove all extraneous programs from the main menu screen. </b>
All the large boxes on the right hand side should be removed. Right click and select unpin from start. Repeat until all the boxes are removed.  These programs take up memory and increase start up time.  This will not delete the program and they will still be available in the menu on the left.  If you want quick access, then put a short cut icon on the task bar at the bottom of the screen.
Another place you can remove programs from startup is in the task manager window on the Startup tab. Right click on the program and click disable; again, this only disables the program from starting at start up. 
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/Window2.JPG)

<p>
<b>Reboot your machine. </b>
Not restarting each day can cause applications and processes to pile up in the Task Manager and, because of this, you can expect slow performance. It is best to start with a clean slate and reboot the machine.
If you are in ArcMap <b>all day long </b> it is best to restart the computer at lunch to clean out the memory.

Restart your computer at the start of each day for peak performance; restarting a PC is a good way to clear out its memory and ensure that any errant processes and services that started running get shut down. 

Restarting closes all the software running on your PC—not only the programs you see running on the task bar, but also dozens of services that might have been started by various programs and never stopped. Restarting can fix mysterious performance problems when the exact cause is hard to pinpoint.

If you keep so many programs, e mail messages, and websites open that you think restarting is a hassle, that's probably a sign you should restart your PC. The more things you have open and the longer you keep them running, the greater the chances your PC will bog down and eventually run low on memory.
</p>

<h3 id="C2"><div align="center"><b>Changes Based on Use</b></div> </h3>

<b>Most of these changes frees up extra memory</b>
<p><b>Changes to Window</b></p>
<p><b>Set Performance options</b>: In settings type Performance in search window and click on Adjust the appearance and performance of windows.  </p>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/performance_setting1.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/performance_setting2.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/performance_setting3.jpg)

“Adjust for best performance” or check mark ‘Custom’ and click on smooth edge of screen fonts.  This will make the fonts on the screen more legible.  

This may not help significantly on newer machines with 16 Gigabytes or more of RAM.

<b>Turnoff transparency</b> in setting>Personalization>color 

<b>Turn off tips and tricks</b> in settings>notifications & actions.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/setting1.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/setting2.jpg)

<b>Clear out all unneeded files on the C drive to make space available or programs to run.</b>
Move all unneeded files from the C: drive to an external drive.  Also use disk cleanup to remove all unneeded files.  In file explorer window, right click on C drive and click on the disk Cleanup button or the right.

<b>Clean out the recycle bin regularly.</b>  This will free up more memory.  

<b>Clean out the C:\Temp </b> folders of unneeded files.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/disk_clean.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/disk_clean2.jpg)

<b>Do not check for GIS connection on your task bar: </b>
If you do not use services and your internet is slow, you can right click on the globe icon in the task window and check mark the never check ARCGIS on line. This may not make a significant difference on faster machines and fast internet connections.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcgis_connection_properties.jpg)
<p>
<b>Use internal extradrive or flash drive in USB3 port for ReadyBoost.</b>
<li>	It may not help with new machines with lots of RAM. </li>
<li>	If you have a SSD card it may not be an option. </li>
Right click on external drive in file explorer and open properties box.  If it can use readyboost the option will be in the window. Screen shot on left shows usable drive and screen shot on the right shows where a drive can not be used.
ReadyBoost allows the system to make use of one of these speedy storage devices as a cache, improving overall performance of the system.  The flash storage device that you choose to use for ReadyBoost should meet the following specifications set by Microsoft:
<li>	Capacity of at least 256 MB, with at least 64 kilobytes (KB) of free space </li>
<li>	At least a 2.5 MB/sec throughput for 4-KB random reads </li>
<li>	At least a 1.75 MB/sec throughput for 1MB random writes </li>
Here's another nice feature: If Windows doesn't think ReadyBoost will provide a performance gain, it will tell you and won't let you enable it. (Right screen shot below). Additional information available in the Appendix.
</p>
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/disk_clean.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/disk_clean2.jpg)


<p>
<b>Adjustments to ArcMap Options</b>
Click Customize > ArcMap Options.
<b>In the ‘General’ tab </b>
<b>Remove check mark </b> for “Make newly added layers visible by default”
<li>	This will load faster because it is not trying to draw the maps. </li>

<b>Uncheck go to last location when Add Data dialog first used. </b>
<li>	This increases the open data window because it is not trying to find some place specific, especially if the last place was on a map service.</li>

<b>In the ‘Data View’ tab </b>
Check mark “Enable hardware acceleration for supported layers on the DataView tab.
</p>
<b>In the ‘Display Cache’ tab 
Clear the Display Cache. </b>
<li>	The display cache facilitates panning and zooming in the existing map but if the cache is retained instead of being cleared from one map to the next there is a big performance hit.</li>
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcmap_options_display_cache.jpg)

<b>Use parallel process function</b> in geoprocessing environments for geoprocessing tasks.

<li>	You can set the processing by number of cores 1-4 or percentages. 50 percent will pass the process over half the cores while 100 percent will pass the process across all cores in your machine. A computer with Intel CORE i7 has four cores. This may not work for all process, but I have seen an increase for many tools. </li>
 ![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/environement_setting_parallel_processing.jpg)

<b>Adjustments in Advanced ArcMap Settings</b>: These need to be changed by your administrator.

<b>Start ‘AdvancedArcMapSettings.exe’</b> in the Utilities folder of Desktop10.X as indicated below.  
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/advanced_arcmap_setting.jpg)
<p>
<b>Raster settings </b>
Do not change if you have limited RAM memory.
If you use large raster set this may help.  If not it can overwelm you RAM and slow the system down.  In the ‘Raster’ tab, set the ‘maximum number of attribute table entries’ to 100,000,000. (Note: Administrator must do the following changes).  This only helps if you have enough RAM to handle the large data files. 
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/advanced_arcmap_setting_raster.jpg)
</p>
<b>JET engine settings</b>
In the ‘Editor’ tab set the ‘JET engine max # of records to calculate’ to 9,000,000.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/advanced_arcmap_setting_editor.jpg)
<b>Data Frame Refresh Rate</b>
In the ‘Data Frame’ tab set ‘Data Frame Refresh Rate’ to 1 mil-secs, so that ArcMap with draw smoother.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/advanced_arcmap_setting_data_frame.jpg)
<b>More ArcMap Catalog settings</b>

<b>Build Pyramids for grids when working with raster maps.</b>
<li>	Right click on grid in Catalog</li>
<li>	Click on Build Pyramids</li>
<li>	Unless you know better use default settings.</li>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcmap_catalog_options_build_pyramids.jpg)

<b>Perform a spatial Index on all Feature Layers </b>
Right click on the feature layer then the “Add” button, and “Create” a new spatial index. This will noticeable speed up querying and rendering of the geodatabase. Delete all unneeded spatial indexes.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/spatial_index.jpg)

<b>More adjustments to the Geoprocessing Environments Settings</b>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/geoprocessing_options.jpg)

<b>Clear out the geoprocessing history </b> by going to Arc Catalog>Geoprocessing > Geoprocessing Options and under ‘Results Management’, change the setting to 'Keep results younger than 1 Day' or never at the bottom of the screen.

<li>	If many geoprocessing operations are run from ArcMap, validating the history of these operations for a period of two weeks has a serious impact on the performance. </li>

<li>	The geoprocessing history is useful if the same processes are executed often but having saved history from many geoprocessing operations can negatively impact performance in Arc Catalog and ArcMap. The geoprocessing history should be reviewed, and processes that will not be repeated should be Removed.
<b>Turn off build pyramids </b> in raster storage if using a big model with intermediate raster products. </li>
<li>	This will make the model process faster by reducing steps to calculate. </li>
<li>	You will need to build a pyramid in Arc Catalog later for faster drawing. </li>

<b>More Geoprocessing Option </b>

<b>Enable “Background Processing”</b> on this same geoprocessing Options screen. Check mark box "Enable"
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/geoprocessing_options_background_processing.jpg)

<b>On the raster tab click on “File formats” </b>
Check the “Search only files that match…” radio button
Then uncheck all raster formats that you do not use.
This will improve loading time because it is not searching for every kind of file. If you do not know which files you use, you can at least delete the ones that you know you do not use.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/advanced_arcmap_setting_raster.jpg)

<b>Data frame properties settings </b>
Setting the auto cache will speed up vector data editing in a map scale extent.
<li>	Right click on editor frame and click on Data frame Properties. </li>
<li>	Check mark Automatically build cache and set minimum. Set editing extent to 5000, Example shown below. </li>
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/advanced_arcmap_setting_data_frame.jpg)
 
<h3 id="C3"><div align="center"><b>General Use Tips</b></div> </h3>

<b>Close all extra applications in task manager: </b> it will free up RAM.


<b>Remove all icon from the desktop. </b> These take up memory and increase startup time.  Move them to another location.  If you really need a quick file then move the file and create a shortcut to the file and put the short cut on the desktop, it takes a lot less memory.  Use the auto sort to arrange the icons.  Sorted icons takes up less memory then scattered icons.

<b>Redirect the TEMP and TMP variable </b> to C:\Temp for your account.
In settings>accounts search for environment and click on Edit environment variables for your account. 
Right screen shot show the changes.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/settings_temp.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/environment_variable.jpg)


<b>Make sure external drives are connected to the USB3 port or the thunderbolt port. </b>
<li>	Store data layers on theses drive for faster access. </li>
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/usb3.jpg)

<b>Use Insomnia </b> on large projects so the computer does not fall asleep.
<li>	Click Start </li>
<li>	Type insomnia in the search window.</li>
<li>	Start program as seen to the right.</li>
<li>	Do not minimize the window, it must be open to work.</li>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/Insomnia2.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/Insomnia.jpg)

<b>Put all data on a local drive with the fewest folders and files. </b>
<li>	ArcMap is programmed to check the validity of all folder connections in the paths in the specific connection. </li>

<b>Convert shapefiles to file-based geodatabase </b> - they will render faster.

<b>Try to keep all projections for each layer the same </b> - on the fly - projections take time.
<li>	Whenever possible, set the projection of the ArcMap data frame to the coordinate system of the largest raster data in the map. </li>
<li>	When raster imagery is being projected on the fly, it contributes to slower performance. Vector data projects on the fly much more quickly than raster data. </li>

<b>Run large process in catalog or at least with the display turned off. </b>

<b>Make joined field permanent and remove the join</b>, joined fields slows down performance. 

<li>	Create a new field and use the calculator to move the data from the joined field to the permanent field.  Then remove the join. </li>
<li>	use the geoprocessing tool that permanently adds the join field to the target table, so you don’t have to do the extra field create and calculation steps. This works well with feature classes, but the tool can be quite slow with shapefiles. </li>

<b>Close the ArcMap tool box before saving the project. </b>
ArcMap will start faster.

<b>Save special tools only to the projects that use them.  </b>
ArcMap is slow to open if you save all the tools to the default settings so that they all load every time.

<b>If ArcMap is taking a long time to load, try renaming the Normal template.</b>
<b>Rename your Normal templates.</b> The normal template is the template that is automatically loaded from your user profile every time you launch ArcGIS for Desktop. It contains the UI customizations you have made, including toolbars, buttons, window placements, and more. These templates can become corrupt, so by renaming them, you will prompt the software to generate a new, default normal template. Here is how to rename your normal template in version 10: 
<li>	Close Arc Catalog and ArcMap.</li>
<li>	Navigate to root %userprofile%\AppData*\Roaming\ESRI\Desktop10.5\ArcMap (*if hidden go to the Tools folder options view).</li>
<li>	Open the Templates folder.</li>
<li>	There will be a ‘Normal.mxt’ file. Right-click on that file and rename it to something besides Normal. Then re-start ArcMap.</li>
<li>	Arc Catalog and Arc Toolbox also have normal templates. If need be, navigate to their respective folders and rename their normal templates as well.</li>
<li>	If this does not help startup then you can restore the old ‘Normal.mxt’.</li>
<li>	You can also make a default backup, so you can always save most of your settings.</li>
<li>	Limit custom toolboxes to be associated with specific MXDs that need them if/when you can. </li>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcmap_templates.jpg)

<b>Minimize the number of network connections </b> to the server that are saved in an ArcMap document. A huge performance hit occurs if an MXD contains many network connections.  Also reduce the number of folders that have to be opened on your computer in catalog.

<b>Navigate to ArcMap > Windows > Image Analysis Window right-click on the raster and choose “Accelerate”. </b> Give ArcMap a few moments to pre-cache the raster and enjoy the smooth and seamless navigation (hold the “Q” button on the keyboard to pan around the dataset continuously).
<li>	This does not work well with a networked raster. </li>
<li>	This process uses the graphics card for rendering instead of RAM.</li>
<li>	This may not help with compacted imagery like Mr. Sid.</li>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/image_analysis.jpg)

<b>Enable Feature Cache </b> from the Table of Contents > Properties.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/feature_cache.jpg)

<b>Set a scale range for large vector layers. </b> Large vector layers are notorious for slow rendering and appear to ‘crawl’ across the screen as they are drawn. This setting can be accessed within the layer properties (see at right). An ‘Out beyond’ setting of greater than 1:250,000 is not recommended. For displaying soil data at scales beyond 1:250,000, the gSSURGO is recommended instead.

<b>Set scales for labels and annotation to speed up drawing. </b>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/set_scale_range.jpg)

<b>Analyze your map </b>
Analyzing your map helps you to improve the drawing performance of your ArcMap documents by generating a list of potential display performance issues—much like a spell checker in a word processing program. Each problem description guides you to suggested updates that you can make to your map layer to address the issue and improve map drawing performance.
<ul>
<li>	Click on File >> Analyze Map (screen shot to the right).</li>
<li>	An inset window will open at the bottom of your screen.</li>
<li>	Errors and warnings give reasons why the map is having poor performance (Example below).</li>
</ul>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/analyze_map.jpg)

There are three types of messages in the <b>Prepare </b>window:
<b><li>Error   </li></b>
<b><li>Warning  </li></b>
<b><li>Message  </li></b>
You can right-click each message to get a quick suggestion on how you can address that specific issue. This will also give you access to a help topic with more information, such as additional repair options. The item in bold in each list will provide the default approach for addressing each issue.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/analyze_map_issue.jpg)

<ul>
<li>	As you evaluate the results in the <b>Prepare </b> window you have the option to address or ignore messages and warnings. If you choose to ignore, you can mark as an exception by right-clicking the message or warning and choosing <b>Mark As Exception</b>. </li>
<li>	Click File > Analyze Map on the main menu. </li>
<li>	The Prepare window with its list of Errors, Warnings, and Messages will be displayed. </li>
</ul>

![]( https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/help.jpg)

<b>Convert floating point to integer in raster maps for faster processing.</b>
<ul>
General rules:
<li>	Integer sums and products take the same time, divisions and modulo are three times slower. </li>
<li>	Floating-point products are twice slower than sums, and divisions even slower. </li>
<li>	Smaller is faster </li>
<li>	64 bits integer precision is slow. </li>
<li>	Float 32 bits is faster than 64 bits on sums, but not different on products and divisions. </li>
<li>	80- and 128-bits precisions should only be used when absolutely necessary, they are very slow. </li>
</ul>

<b>Do not use Personal Geodatabases (PGDB) (.mdb) format, use file geodatabase (GDB). </b>
Display, selection, and geoprocessing issues exist when using .mdb files These issues seem to be related to performance (e.g., on machines with both spinning disks and SSDs: about 60 seconds to open a 100 record, 500kb shapefile, another 60 seconds to export (locally)) which then may or may not contribute to the overall flaky behavior that we get in the desktop (i.e., random features just not appearing in the map).
Figure to the right show time to display different file types; shape files are the slowest and file geodatabases is the quickest.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/data_access.jpg)
 
<h3 id="C4"><div align="center"><b>Summary list of best practices in ArcMap</b></div></h3>
Many of these practices can be looked up in ESRI help if you do not know how to do it.  They are listed in order from simple to more complex.  You may never encounter many of these using basic GIS.  Some of them may not significantly help rendering with faster SSD cards and larger RAM sized computers.
<ul>
<li>	Less is more. Turn off all unnecessary layers  </li>
<dd>o	Start simple. </dd>
<dd>o	Use field visibility. </dd>
<li>	Use scale dependencies: </li>
<dd>o	Display appropriate data for the given scale. </dd>
<dd>o	Display the same number of features at all scales. </dd>
<li>	Select the appropriate point representation: </li>
<dd>o	Use single-layer simple or character markers. </dd>
<dd>o	Use Enhanced Metafiles instead of bitmaps. </dd>
<dd>o	Use integer fields for symbol values. </dd>
<dd>o	Avoid halos, complex shapes, and masking. </dd>
<li>	Select the appropriate lines and polygons: </li>
<dd>o	Use the ESRI Optimized style. </dd>
<dd>o	Avoid cartographic lines and polygon outlines. </dd>
<li>	Use appropriate text and labeling: </li>
<dd>o	Use annotation instead of labels. </dd>
<dd>o	Use indexed fields. </dd>
<dd>o	Use label and feature conflict weights sparingly. </dd>
<dd>o	Avoid special effects (fill patterns, halos, callouts, and back grounds). </dd>
<dd>o	Avoid very large text size (60+ pts). </dd>
<dd>o	Avoid Maplex for dynamic labeling (avoid over-use). </dd>
<li>	Image parameters: </li>
<dd>o	Limit the maximum image size per request. </dd>
<dd>o	Limit the maximum number of Rasters per mosaic. </dd>
<dd>o	Select the optimum resampling method. </dd>
<ul>	Display discrete data with (Nearest Neighbor or Majority) </ul>
<ul>	Display continuous data with (Bilinear Interpolation or Cubic Convolution) </ul>
<dd>o	Use the optimum compression method. </dd>
<dd>o	Set the optimum compression quality. </dd>
<dd>o	Set the optimum mosaic method. </dd>
<li>	Catalog parameters: </li>
<dd>o	Limit the maximum number of records returned per request (mosaic dataset only). </dd>
<dd>o	Select the appropriate metadata level. </dd>
<ul>	Basic, full, or none </ul>
<li>	Set the appropriate allowed fields (mosaic dataset only). </li>
<li>	Download parameters: </li>
<dd>o	Select appropriate output and virtual directories. </dd>
<dd>o   Identify supported image return type. </dd>
</ul>

<div align="center"><h3 id="C5"><b>Other New Functions<b></h3></div>
<ul>
1.	You can now rename and change the field’s types in the file geodatabase after the field has been created.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/feature_class_prop.jpg)

<li>	Open the feature class properties in a file geodatabase, navigate to fields and you’ll find out that you can now rename them or select a different data type.  Warning you can lose some data when changing data types. </li>

<b>2.	Export data table to Excel </b>
You no longer must export the tabular data to dBase tables in ArcMap and then open them in EXCEL to save as CSV or XLS documents. Use the tool to convert the data straight to XLS! 

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/table_excel.jpg)

<b>3.	Creating PDF with location data embedded. </b>
</ul>
<ul>
Next time, before exporting your map to PDF, try the following:
<li>	In ArcMap navigate to File > Export Map</li>
<li>	Set the output format to PDF; switch to the ‘Advanced tab’ and make sure that the following options are selected:</li>
<li>	Export PDF layers and Feature Attributes</li>
<li>	‘Export Map Geo-reference’ Information is checked.</li>

Export your map to PDF and open it in your default PDF reader (often Adobe Reader).
<li>	In Adobe Reader navigate to Edit > Analysis Tools and enable one of the following tools:</li>
<dd>o	The Geospatial Location tool will be displaying the coordinates as Latitudes and Longitudes as you move the cursor in the data frame</dd>
</ul>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/analysis.jpg)

The Object Data Tool will show you the GIS attributes that have been embedded in the PDF document. Just double-click on the feature of interest and the attributes will show in the window on the left.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/object_data_tool.jpg)

Additional Resources:
[ArcMap Tips and Tricks: The 7 Golden Rules](http://gisgeography.com/arcmap-tips-and-tricks-golden-rules/)