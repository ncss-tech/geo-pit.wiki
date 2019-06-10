Compiled by Kevin Godsey

# **Table of Contents**

<div align="left"><a href="#C1">1.	Adjustments to Windows </a></div>
<div align="left"><a href="#C2">2.	Adjustments in Advanced ArcMap Settings</a></div>
<div align="left"><a href="#C3">3.	Adjustments to ArcCatalog Settings</a></div>
<div align="left"><a href="#C4">4.	Adjustments to ArcMap Geoprocessing Settings</a></div>
<div align="left"><a href="#C5">5.	Adjustments to ArcMap Options</a></div>
<div align="left"><a href="#C6">6.	Other Best Practices</a></div>
<div align="left"><a href="#C7">7.	Other New ArcMap Functions</a></div>

<div align="center"><h3 id="C1"> Adjustments to Windows </h3></div>

<b>Remove all extraneous programs from the main menu screen. </b>
All the large boxes on the righthand side should be removed. Right click and select unpin from start. Repeat until all the boxes are removed.  These programs take up memory and increase start up time.  This will not delete the program and they will still be available in the menu on the left.  If you want quick access, then put a short cut icon on the taskbar at the bottom of the screen. 
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/Window.JPG)

Another place you can remove programs from start up is in the task manager window on the Startup tab. Right click on the program and click disable; again, this only disables the program from starting at start up. 

**Remove all icon from the desktop.**  These take up memory and increase startup time.  Move them to another location.  If you really need a quick file then move the file and create a shortcut to the file and put the short cut on the desktop, it takes a lot less memory.  Use the auto sort to arrange the icons.  Sorted icons takes up less memory then scattered icons.

**Reboot your machine.** Not restarting each day can cause applications and processes to pile up in the Task Manager and, because of this, you can expect slow performance. It is best to start with a clean slate and reboot the machine.
If you are in ArcMap **all day long** it is best to restart the computer at lunch to clean out the memory.

Restart your computer at the start of each day for peak performance; restarting a PC is a good way to clear out its memory and ensure that any errant processes and services that started running get shut down. 

Restarting closes all the software running on your PC—not only the programs you see running on the taskbar, but also dozens of services that might have been started by various programs and never stopped. Restarting can fix mysterious performance problems when the exact cause is hard to pinpoint.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/task_manager.jpg)

If you keep so many programs, e mail messages, and websites open that you think restarting is a hassle, that's probably a sign you should restart your PC. The more things you have open and the longer you keep them running, the greater the chances your PC will bog down and eventually run low on memory.
<div align="center"> <b>
Windows setting
</b> </div>
<b>Set Performance options:</b> In settings type Performance in search window and click on Adjust the appearance and performance of windows.  “Adjust for best performance” or check mark ‘Custom’ and click on smooth edge of screen fonts.  This will make the fonts on the screen more legible.  

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/performance_setting1.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/performance_setting2.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/performance_setting3.jpg)







This may not help significantly on newer machines with 16 Gigabytes or more of RAM.

**Turnoff transparency** in setting>Personalization>color 




Turn off tips and tricks in settings>notifications & actions.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/setting1.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/setting2.jpg)


**Clear out all unneeded files on the C drive to make space available or programs to run.**
Move all unneeded files from the C: drive to an external drive.  Also use disk cleanup to remove all unneeded files.  In file explorer window, right click on C drive and click on the disk Cleanup button or the right.

**Clean out the recycle bin regularly.**  This will free up more memory.  
**Clean out the C:\Temp** folders of unneeded files.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/disk_clean.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/disk_clean2.jpg)











**Close all extra applications in task manager:** it will free up RAM.

**Use internal extradrive or flash drive in USB3 port for ReadyBoost.**
* 	It may not help with new machines with lots of RAM.
*	If you have a SSD card it may not be an option.

Right click on external drive in fashport and open properties box.  If it can use readyboost the option will be in the window. Screen shot on left shows usable drive and screen shot on the right shows where a drive can not be used.

ReadyBoost allows the system to make use of one of these speedy storage devices as a cache, improving overall performance of the system.  The flash storage device that you choose to use for ReadyBoost should meet the following specifications set by Microsoft:
* 	Capacity of at least 256 MB, with at least 64 kilobytes (KB) of free space
* 	At least a 2.5 MB/sec throughput for 4-KB random reads
* 	At least a 1.75 MB/sec throughput for 1MB random writes

Here's another nice feature: If Windows doesn't think ReadyBoost will provide a performance gain, it will tell you and won't let you enable it. (Right screen shot below). Additional information available in the Appendix.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/data_properties.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/data_properties2.jpg)


**Redirect the TEMP and TMP variable** to C:\Temp for your account.
In settings>accounts search for environment and click on Edit environment variables for your account. 
Right screen shot show the changes.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/settings_temp.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/environment_variable.jpg)









**Make sure external drives are connected to the USB3 port or the thunderbolt port.**
*	Store data layers on theses drive for faster access.
* 	USB3 icon shown to the right.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/usb3.jpg)

**Use Insomnia** on large projects so the computer does not fall asleep.
* 	Click Start
* 	Type insomnia in the search window.
* 	Start program as seen to the right.
* 	Do not minimize the window, it must be open to work.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/Insomnia2.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/Insomnia.jpg)




**Set Process to high priority:** In Task manager on the ‘Processes tab’, right click on ‘ArcGISCacheMgr.exe*32’ and set the priority to “high” if you have multiple programs running simultaneously.
This will give ArcMap priority over other programs that are running especially if any of your layers are being accessed over the internet and Outlook is trying to download mail.

Priority on other Arc Processes may also be changed to High if needed.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/high_priority.jpg)
 
<h3 id="C2"><div align="center"><b>Adjustments in Advanced ArcMap Settings
</b></div> </h3>


**Start ‘AdvancedArcMapSettings.exe’** in the Utilities folder of Desktop10.5 as indicated below.  These need to be changed by your administrator.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/advanced_arcmap_setting.jpg)

**Raster settings**
In the ‘Raster’ tab, set the ‘maximum number of attribute table entries’ to 100,000,000. (Note: Administrator must do the following changes).

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/advanced_arcmap_setting_raster.jpg)

**JET engine settings**
In the ‘Editor’ tab set the ‘JET engine max # of records to calculate’ to 9,000,000.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/advanced_arcmap_setting_editor.jpg)

**Data Frame Refresh Rate**
In the ‘Data Frame’ tab set ‘Data Frame Refresh Rate’ to 1 msecs, so that ArcMap with draw smoother.
(Screen shot below).

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/advanced_arcmap_setting_data_frame.jpg)

<b>Do not check for GIS connection:</b>You can right click on the globe icon in the task window and check mark the never check ARCGIS on line. If you do not use the service. This may not make a significant difference on faster machines and fast internet connections.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcgis_connection_properties.jpg)

<h3 id="C3"><div align="center"><b>Adjustments to ArcCatalog Settings</b></div> </h3>
<b>You can change your home folder in ArcMap/Catalog view.</b> (Not ArcCatalog).
At the ArcGIS 10.1 release, you can redirect your Default Geodatabase through the Catalog Window Options in ArcMap. Click the button on the top right corner of the Catalog Window and then click the ‘Home Folder’ tab. You can set a new location for your Home Folder by clicking the browse button and navigating to your desired location. Put the home folder on your extra internal drive or the C: drive for faster response.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcmap_catalog_options.jpg)

**Build Pyramids for grids if not already done.**
* 	Right click on grid in Catalog
* 	Click on Build Pyramids
* 	Unless you know better use default settings.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcmap_catalog_options_build_pyramids.jpg)









**Compact the geodatabase.**
* 	Compacting will defragment the geodatabase, which will improve its speed.  Right click on the geodatabase in catalog then Administration then Compact Database. Compact the default and Scratch databases regularly.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcmap_catalog_options_compact_database.jpg)













**Compress File Geodatabase.**
<ul>
<li>	Compress the file geodatabase for faster analysis and storage use.
As a geodatabase is edited over time, the adds and deletes tables increase in size. The Compress geoprocessing tool removes edits not referenced by a version and compresses edits common to all versions back to the business table, thereby increasing the performance of the geodatabase.</li>
<li>	Rebuilding indexes
Your indexes may become fragmented after geodatabase compression. Running the Rebuild Indexes tool may therefore offer a small performance boost. </li>
</ul>




**Preform a spatial Index on all maps**
Within the feature class setting for the “MUPOLYGON” “Add” an index for MUKEY, and “Delete” and “Create” a new spatial index. This will noticeable speed up querying and rendering of the geodatabase

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/spatial_index.jpg)










<div align="center"><h3 id="C4"><b>Adjustments to the ArcMap Geoprocessing Environments Settings</b<></h3></div>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/geoprocessing_options.jpg)

**Clear out the geoprocessing history** by going to Arc Catalog>Geoprocessing > Geoprocessing Options and under ‘Results Management’, change the setting to 'Keep results younger than 1 Day' or never at the bottom of the screen.

* 	If many geoprocessing operations are run from ArcMap, validating the history of these operations for a period of two weeks has a serious impact on the performance.

* 	The geoprocessing history is useful if the same processes are executed often but having saved history from many geoprocessing operations can negatively impact performance in Arc Catalog and ArcMap. The geoprocessing history should be reviewed, and processes that will not be repeated should be deleted.

**Enable “Background Processing”** on this same geoprocessing Options screen. Check mark box "Enable"

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/geoprocessing_options_background_processing.jpg)













**Copy the default.gdb** to another local drive or C drive in file explorer. 
* 	Copy the default database in your documents folder and paste it twice into the C:\geodata and rename the two databases as ‘Default’ and ‘Scratch’.
* 	Redirect the workspace in Geoprocessing >> Environments (see below).
* 	If possible, put the ‘Default’ and ‘Scratch’ databases on different drives that way if they are accessed simultaneously the process will be faster.
* 	Delete all unneeded files and compact both geodatabases.

**Local Cache:** Also, move the Local Caches folder to a local drive in your computer or the C drive.
* Redirect the cache path to that folder in the Environment settings (see below).

 ![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/environement_setting_workspace.jpg)


**Turn off build pyramids** in raster storage if using a big model with intermediate raster products.
* 	This will make the model process faster by reducing steps to calculate.
* 	You will need to build a pyramid in Arc Catalog later for faster drawing.

 ![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/raster_storage.jpg)

**Use parallel process function** in geoprocessing environments for geoprocessing tasks.
* 	You can set the processing by number of cores 1-4 or percentages. 50 percent will pass the process over half the cores while 100 percent will pass the process across all cores in your machine. A computer with Intel CORE i7 has four cores. This may not work for all process, but I have seen an increase for many tools.

 ![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/environement_setting_parallel_processing.jpg)


<h3 id="C5"><div align="center"><b>Adjustments to ArcMap Options</b></div></h3>

Click Customize > ArcMap Options.

**In the ‘General’ tab**
**Remove check mark** for “Make newly added layers visible by default”
* 	This will load faster because it is not trying to draw the maps.

**Uncheck go to last location when Add Data dialog first used.**
* 	This increases the open data window because it is not trying to find some place specific, especially if the last place was on a map service.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcmap_options.jpg)

**In the ‘Display Cache’ tab**
**Clear the Display Cache.** 
* 	The display cache facilitates panning and zooming in the existing map but if the cache is retained instead of being cleared from one map to the next there is a big performance hit.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcmap_options_display_cache.jpg)

Create a folder in C:\geodata and name it Local Caches.  Change the path to this folder for the display cache.


**In the ‘Data View’ tab**

Check mark “Enable hardware acceleration for supported layers on the DataView tab.


![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcmap_options_data_view.jpg)









**On the raster tab click on “File formats”**
Check the “Search only files that match…” radio button
Then uncheck all raster formats that you do not use.
This will improve loading time because it is not searching for every kind of file. 

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcmap_options_raster.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/raster_file_format_prop.jpg)

















**Data frame properties settings**
Setting the auto cache will speed up vector data editing in a map scale extent.
* 	Right click on editor frame and click on Data frame Properties.
* 	Check mark Automatically build cache and set minimum. Set editing extent to 5000, Example shown below.

 ![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/data_frame_prop1.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/data_frame_prop.jpg)

<div align="center"><h3 id="C6"><b>Other Best Practices<b></h3></div>

**Put all data on a local drive with the fewest folders and files.**
* 	ArcMap is programmed to check the validity of all folder connections in the paths in the specific connection.

**Convert shapefiles to file-based geodatabase** - they will render faster.
**Try to keep all projections for each layer the same** - on the fly - projections take time.
* 	Whenever possible, set the projection of the ArcMap data frame to the coordinate system to the largest raster data in the map.
* 	When raster imagery is being projected on the fly, it contributes to slower performance. Vector data projects on the fly much more quickly than raster data.

**Run large process in catalog**

**Make joined field permanent and remove the join,** Joined fields slows down performance. Create a new field and use the calculator to move the data from the joined field to the permanent field.  Then remove the join. Adding the table to the file geodatabase, also helps performance. 

**If ArcMap is taking a long time to load, try renaming the Normal template.**
**Rename your Normal templates.** The normal template is the template that is automatically loaded from your user profile every time you launch ArcGIS for Desktop. It contains the UI customizations you have made, including toolbars, buttons, window placements, and more. These templates can become corrupt, so by renaming them, you will prompt the software to generate a new, default normal template. Here is how to rename your normal template in version 10: 
* 	Close Arc Catalog and ArcMap.
* 	Navigate to root %userprofile%\AppData*\Roaming\ESRI\Desktop10.5\ArcMap (*if hidden go to the Tools folder options view).
* 	Open the Templates folder.
* 	There will be a ‘Normal.mxt’ file. Right-click on that file and rename it to something besides Normal. Then re-start ArcMap.
* 	Arc Catalog and Arc Toolbox also have normal templates. If need be, navigate to their respective folders and rename their normal templates as well.
* 	If this does not help startup then you can restore the old ‘Normal.mxt’.
* 	You can also make a default backup so you can always save most of your settings.
	
 
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/arcmap_templates.jpg)


**Minimize the number of network connections** to the server that are saved in an ArcMap document. A huge performance hit occurs if an MXD contains many network connections.

**Navigate to ArcMap > Windows > Image Analysis Window right-click on the raster and choose “Accelerate”.** Give ArcMap a few moments to pre-cache the raster and enjoy the smooth and seamless navigation (hold the “Q” button on the keyboard to pan around the dataset continuously).
* 	This does not work well with a networked raster.
* 	This process uses the graphics card for rendering instead of RAM.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/image_analysis.jpg)




**Enable Feature Cache** from the Table of Contents > Properties.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/feature_cache.jpg)








**Set a scale range for large vector layers**. Large vector layers are notorious for slow rendering, and appear to ‘crawl’ across the screen as they are drawn; particularly the map unit polygons. This setting can be accessed within the layer properties (see at right). An ‘Out beyond’ setting of greater than 1:250,000 is not recommended. For displaying soil data at scales beyond 1:250,000, the gSSURGO is recommended instead.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/set_scale_range.jpg)




**Analyze your map**
Analyzing your map helps you to improve the drawing performance of your ArcMap documents by generating a list of potential display performance issues—much like a spell checker in a word processing program. Each problem description guides you to suggested updates that you can make to your map layer to address the issue and improve map drawing performance.

* 	Click on File >> Analyze Map (screen shot to the right).
* 	An inset window will open at the bottom of your screen.
* 	Errors and warnings give reasons why the map is having poor performance (Example below).

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/analyze_map.jpg)

There are three types of messages in the Prepare window:
<ul>
<li><b>Error</b></li>
<li><b>Warning</b></li>
<li><b>Message</b></li>
</ul>
You can right-click each message to get a quick suggestion on how you can address that specific issue. This will also give you access to a help topic with more information, such as additional repair options. The item in bold in each list will provide the default approach for addressing each issue.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/analyze_map_issue.jpg)

* 	As you evaluate the results in the **Prepare** window you have the option to address or ignore messages and warnings. If you choose to ignore, you can mark as an exception by right-clicking the message or warning and choosing **Mark As Exception**.
* 	Click **File > Analyze Map** on the main menu.
* 	The **Prepare** window with its list of Errors, Warnings, and Messages will be displayed.

![]( https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/help.jpg)

**Convert floating point to integer for faster processing.**
General rules
* 	Integer sums and products take the same time, divisions and modulo are three times slower.
* 	Floating-point products are twice slower than sums, and divisions even slower.
* 	Smaller is faster
* 	64 bits integer precision is really slow.
* 	Float 32 bits is faster than 64 bits on sums, but not really different on products and divisions.
* 	80 and 128 bits precisions should only be used when absolutely necessary, they are very slow.

**Do not  use** Personal Geodatabases **(PGDB)** (.mdb) format, use file geodatabase **(GDB)**.
Display, selection, and geoprocessing issues exist when using .mdb files These issues seem to be related to performance (e.g., on machines with both spinning disks and SSDs: about 60 seconds to open a 100 record, 500kb shapefile, another 60 seconds to export (locally)) which then may or may not contribute to the overall flaky behavior that we get in the desktop (i.e., random features just not appearing in the map).
Figure to the right show time to display different file types; shape files are the slowest and file geodatabases is the quickest.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/data_access.jpg)

**Summary list of practices to do when in ArcMap.**

Many of these practices can be looked up in ESRI help if you do not know how to do it.  They are listed in order from simple to more complex.  Many of these you may never encounter using basic GIS.  Some of them may not significantly help rendering with faster SSD cards and larger RAM sized computers.

<ul>
   <li>Less is more. Turn off all unnecessary layers </li>
   <dd>o Start simple.</dd>
   <dd>o Use field visibility.</dd>
   <li>Use scale dependencies:</li>
   <dd>o Display appropriate data for the given scale. </dd>
   <dd>o Display the same number of features at all scales.</dd>
<li> 	Select the appropriate point representation:</li>
<dd>o	Use single-layer simple or character markers.</dd>
<dd>o	Use Enhanced Metafiles instead of bitmaps.</dd>
<dd>o	Use integer fields for symbol values.</dd>
<dd>o	Avoid halos, complex shapes, and masking.</dd>
<li>	Select the appropriate lines and polygons:</li>
<dd>o	Use the ESRI Optimized style.</dd>
<dd>o	Avoid cartographic lines and polygon outlines.</dd>
<li>	Use appropriate text and labeling:</li>
<dd>o	Use annotation instead of labels.</dd>
<dd>o	Use indexed fields.</dd>
<dd>o	Use label and feature conflict weights sparingly.</dd>
<dd>o	Avoid special effects (fill patterns, halos, callouts, and back grounds).</dd>
<dd>o	Avoid very large text size (60+ pts).</dd>
<dd>o	Avoid Maplex for dynamic labeling (avoid over-use).</dd>
<li>	Image parameters:</li>
<dd>o	Limit the maximum image size per request.</dd>
<dd>o	Limit the maximum number of rasters per mosaic.</dd>
<dd>o	Select the optimum resampling method.</dd>
<ul>	Display discrete data with (Nearest Neighbor or Majority)</ul>
<ul>	Display continuous data with (Bilinear Interpolation or Cubic Convolution)</ul>
<dd>o	Use the optimum compression method.</dd>
<dd>o	Set the optimum compression quality.</dd>
<dd>o	Set the optimum mosaic method.</dd>
<li> 	Catalog parameters:</li>
<dd>o	Limit the maximum number of records returned per request (mosaic dataset only).</dd>
<dd>o	Select the appropriate metadata level.</dd>
<ul>	Basic, full, or none</ul>
<li>	Set the appropriate allowed fields (mosaic dataset only).</li>
<li>	Download parameters:</li>
<dd>o	Select appropriate output and virtual directories.</dd>
<dd>o	Identify supported image return type. </dd>
</ul>

<h3 id="C7"><div align="center"><b>Other New ArcMap functions </b></div> </h3>

1.	You can now rename and change the field’s types in the file geodatabase after the field has been created.

* 	Open the feature class properties in a file geodatabase, navigate to fields and you’ll find out that you can now rename them or select a different data type.  Warning you can lose some data when changing data types.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/feature_class_prop.jpg)

2.	**Export data table to Excel**
You no longer must export the tabular data to dBase tables in ArcMap and then open them in EXCEL to save as CSV or XLS documents. Use the tool to convert the data straight to XLS! 

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/table_excel.jpg)


3.	**Creating PDF with location data imbedded.**

Next time, before exporting your map to PDF, try the following:
* 	In ArcMap navigate to File > Export Map
* 	Set the output format to PDF; switch to the ‘Advanced tab’ and make sure that the following options are selected:
* 	Export PDF layers and Feature Attributes
* 	‘Export Map Geo-reference’ Information is checked.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/export_map.jpg)

Export your map to PDF and open it in your default PDF reader (often Adobe Reader).
* 	In Adobe Reader navigate to Edit > Analysis Tools and enable one of the following tools:
<ul>o	The Geospatial Location tool will be displaying the coordinates as Latitudes and Longitudes as you move the cursor in the data frame </ul>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/analysis.jpg)

The Object Data Tool will show you the GIS attributes that have been embedded in the PDF document. Just double-click on the feature of interest and the attributes will show in the window on the left.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster_win10/object_data_tool.jpg)

Additional Resources:
* [ArcMap Tips and Tricks: The 7 Golden Rules](http://gisgeography.com/arcmap-tips-and-tricks-golden-rules/)
* [How to Make ESRI Desktop ArcMap Faster](https://github.com/ncss-tech/geo-pit/wiki/How-to-Make-ESRI-Desktop-ArcMap-Faster)