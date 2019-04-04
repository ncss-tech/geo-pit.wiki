Compiled by Kevin Godsey 

[How to Make ESRI Desktop ArcMap Faster ~ Windows 10](https://github.com/ncss-tech/geo-pit/wiki/How-to-Make-ESRI-Desktop-ArcMap-Faster-~-Windows-10)

# **Table of Contents**

<div align="left"><a href="#C1">1.	Adjustments to Windows </a></div>
<div align="left"><a href="#C2">2.	Adjustments in Advanced ArcMap Settings</a></div>
<div align="left"><a href="#C3">3.	Adjustments to ArcCatalog Settings</a></div>
<div align="left"><a href="#C4">4.	Adjustments to ArcMap Geoprocessing Settings</a></div>
<div align="left"><a href="#C5">5.	Adjustments to ArcMap Options</a></div>
<div align="left"><a href="#C6">6.	Other Best Practices</a></div>
<div align="left"><a href="#C7">7.	Other New ArcMap Functions</a></div>

<div align="center"><h3 id="C1"> Adjustments to Windows </h3></div>
<b>Reboot your machine</b>. Not restarting each day can cause applications and processes to pile up in the Task Manager and, because of this, you can expect slow performance. It is best to start with a clean slate and reboot the machine.
If you are in ArcMap all day long it is best to restart the computer at lunch to clean out the memory.
Restart your computer at the start of each day for peak performance; restarting a PC is a good way to clear out its memory and ensure that any errant processes and services that started running get shut down. 

Restarting closes all the software running on your PC—not only the programs you see running on the taskbar, but also dozens of services that might have been started by various programs and never stopped. Restarting can fix mysterious performance problems when the exact cause is hard to pinpoint.

If you keep so many programs, e mail messages, and websites open that you think restarting is a hassle, that's probably a sign you should restart your PC. The more things you have open and the longer you keep them running, the greater the chances your PC will bog down and eventually run low on memory.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/performance_options2.jpg)

**Set Performance options:** “Adjust for best performance” (screen shot on left or custom screen shot on the right). Search for ‘Adjust Appearance’ from the Start menu. Check mark ‘Custom’ and **uncheck** all lines in green. This may not help significantly on newer machines with 16 Gigabytes or more of RAM.

**Clear out all unneeded files on the C drive to clear out  space for programs to run.**
* 	See paper on redirecting C:\TEMP and other files to D drive.

**Use internal extradrive or flash drive in USB3 port for ReadyBoost.**
* 	Again with new machines with lots of RAM it may not help.
* 	If you have a SSD card it may not be an option.

ReadyBoost allows the system to make use of one of these speedy storage devices as a cache, improving overall performance of the system.  The flash storage device that you choose to use for ReadyBoost should meet the following specifications set by Microsoft:
* 	Capacity of at least 256 MB, with at least 64 kilobytes (KB) of free space
* 	At least a 2.5 MB/sec throughput for 4-KB random reads
* 	At least a 1.75 MB/sec throughput for 1MB random writes
Here's another nice feature: If Windows doesn't think ReadyBoost will provide a performance gain, it will tell you and won't let you enable it. (Right screen shot below). Additional information available in the Appendix.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/datadrive_properties_removable_disk.jpg)

****Clear all extraneous icons from your desk top:****  Move files to appropriate folders and move any short cuts that are used regularly to the taskbar.  This will free up more memory that will be available for programs to function.  Also, use the organize icons so they align on the left side of the screen; scattered icons take more memory.


**Redirect the TEMP and TMP variable** to C:\TEMP for your account or have Administrator do it for all accounts.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/control_panel_environment_variables.jpg)

**Set the computer to work offline.**
In File Explorer, highlight the H drive and set the computer to ‘Work offline’.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/work_offline.jpg)


Working offline can provide a faster experience accessing Desktop, Documents, Favorites or other offline folder as it uses the offline cache on the hard drive.  Group Policy on computers sets a threshold based on network speed. If the threshold is exceeded, offline mode will automatically be set. In some cases, the threshold may not be exceeded and access to the H: drive may be slow. The computer can be set to offline mode manually.
Note – Online/offline mode only affects the H: the speed of the drive. F: and S: drive speed will remain dependent on network speed.
If experiencing any of the symptoms below, going to offline mode will force the computer to use offline cache on hard drive. This will result in faster access to Desktop, Documents, Favorites or other offline folders. 
* 	Slowness accessing files on your H: drive 
* 	Issues with mouse not able to select Favorites in Internet Explorer 
* 	Slowness working in ArcMap or Toolkit 

**Make sure external drives are connected to the USB3 port or the thunderbolt port.** ![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/usb3.png)
* 	Store data layers on these drives for faster access.
* 	USB3 icon shown to the right.


**Use Insomnia** on large projects so the computer does not fall asleep.
* 	Click Start
* 	Type insomnia in the search window.
* 	Start program as seen to the right.
* 	Do not minimize the window, it has to be open to work.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/insomnia.jpg)







**Set Process to high priority:** In Task manager on the ‘Processes tab’, right click on ‘ArcGISCacheMgr.exe*32’ and set the priority to “high” if you have multiple programs running simultaneously.
This will give ArcMap priority over other programs that are running especially if any of your layers are being accessed over the internet and Outlook is trying to download mail.
Priority on other Arc Processes may also be changed to High if needed.
 ![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/windows_task_manager.jpg)

<h3 id="C2"><div align="center"><b>Adjustments in Advanced ArcMap Settings
</b></div> </h3>

**Start ‘AdvancedArcMapSettings.exe’** in the Utilities folder of Desktop10.3 as indicated below.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/advanced_arcmap_settings.jpg)

**Raster settings** 
In the ‘Raster’ tab, set the ‘maximum number of attribute table entries’ to 100,000,000. (Note: Administrator must do the following changes).

**JET engine settings**
In the ‘Editor’ tab set the ‘JET engine max # of records to calculate’ to 9,000,000.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/jet_engine.jpg)

**Data Frame Refresh Rate**
In the ‘Data Frame’ tab set ‘Data Frame Refresh Rate’ to 1 msecs, so that ArcMap with draw smoother.
(Screen shot below).
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/data_refresh.jpg)







**Do not check for GIS connection:** You can right click on the globe icon in the task window and check mark the never check ARCGIS on line. If you do not use the service. This may not make a significant difference on faster machines and fast internet connections.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/arcgis_connection_properties.jpg)

 
<h3 id="C3"><div align="center"><b>Adjustments to ArcCatalog Settings</b></div> </h3>
**You can change your home folder in ArcMap/Catalog view.** (Not Arc Catalog).
At the ArcGIS 10.1 release, you can redirect your Default Geodatabase through the Catalog Window Options in ArcMap. Click the button on the top right corner of the Catalog Window and then click the ‘Home Folder’ tab. You can set a new location for your Home Folder by clicking the browse button and navigating to your desired location. Put the home folder on your extra internal drive or the C: drive for faster response.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/catalog_options_home_folder.jpg)

**Clear out the geoprocessing history** by going to Arc Catalog>Geoprocessing > Geoprocessing Options and under ‘Results Management’, change the setting to 'Never Save' or 'Keep results younger than 1 Day'.
* 	If many geoprocessing operations are run from ArcMap, validating the history of these operations for a period of two weeks has a serious impact on the performance.

* 	The geoprocessing history is useful if the same processes are executed often, but having saved history from many geoprocessing operations can negatively impact performance in Arc Catalog and ArcMap. The geoprocessing history should be reviewed, and processes that will not be repeated should be deleted.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/geoprocessing_options.jpg)

**Enable “Background Processing”** on this same geoprocessing Options screen.

**Build Pyramids for grids if not already done.**
*       Right click on grid in Catalog
* 	Click on Build Pyramids
* 	Unless you know better use default settings.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/build_pyramids.jpg)










**Compact the geodatabase.**
* 	Compacting will defragment the geodatabase, which will improve its speed.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/compact_database.jpg)








**Compress File Geodatabase **
*       Compress the File Geodatabase for faster analysis and storage use. 

**Preform a spatial Index on all maps **
Within the feature class setting for the “MUPOLYGON” “Add” an index for MUKEY, and “Delete” and “Create” a new spatial index. This will noticeable speed up querying and rendering of the geodatabase
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/spatial_index.jpg)







 
<div align="center"><h3 id="C4"><b>Adjustments to the ArcMap Geoprocessing Environments Settings</b<></h3></div>

**Copy the default.gdb** to another local drive or C drive.
* 	Copy the database and paste it twice into the local drive and rename the two databases as ‘Default’ and ‘Scratch’.
* 	Redirect the workspace in Geoprocessing >> Environments (see below).
* 	If possible, put the ‘Default’ and ‘Scratch’ databases on different drives that way if they are accessed simultaneously the process will be faster.
* 	Creating a lot of temporary data in the scratch geodatabase can fill it up with dead records. Occasionally compact the scratch geodatabase by right-clicking the database in ArcCatalog and select Adminstration/Compact
**Local Cache**: Also, move the Local Caches folder to a local drive in your computer or the C drive.
* 	Redirect the cache path to that folder in the Environment settings (see below).
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/local_cache.jpg)
 

**Turn off build pyramids** in raster storage if using a big model with intermediate raster products.
* 	This will make the model process faster by reducing steps to calculate.
* 	You will need to build a pyramid in Arc Catalog later for faster drawing.

 ![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/raster_storage.jpg)

**Use parallel process function** in geoprocessing environments for geoprocessing tasks.
* 	You can set the processing by number of cores 1-4 or percentages. 50 percent will pass the process over half the cores while 100 percent will pass the process across all cores in your machine. A computer with Intel CORE i7 has four cores. This may not work for all process, but I have seen an increase for many tools.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/parallel_processing.jpg)
 


<h3 id="C5"><div align="center"><b>Adjustments to ArcMap Options</b></div></h3>

Click Customize > ArcMap Options.
**In the ‘General’ tab**
**Remove check mark** for “Make newly added layers visible by default”
* 	This will load faster because it is not trying to draw the maps.
**Uncheck go to last location when Add Data dialog first used.**
* 	This increases the open data window because it is not trying to find some place specific, especially if the last place was on a map service.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/general_tab.jpg)

**In the ‘Display Cache’ tab **  

**Clear the Display Cache. **
* 	The display cache facilitates panning and zooming in the existing map but if the cache is retained instead of being cleared from one map to the next there is a big performance hit.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/display_cache.jpg)


**In the ‘Data View’ tab**

**Check mark** “Enable hardware acceleration for supported layers on the DataView tab.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/data_view.jpg)

**On the 'Raster' tab click on “File formats”**
Check the “Search only files that match…” radio button
Then uncheck all raster formats that you do not use.
This will improve loading time because it is not searching for every kind of file.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/raster_tab_arcmap_options.jpg)
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/raster_file_formats_prop.jpg)










 
<div align="center"><h3 id="C6"><b>Other Best Practices<b></h3></div>

**Put all data on a local drive with the fewest folders and files.**
* 	ArcMap is programmed to check the validity of all folder connections in the paths in the specific connection.

**Convert shapefiles to file-based geodatabase** - they will render faster.
**Try to keep all projections for each layer the same** - on the fly - projections take time.
* 	Whenever possible, set the projection of the ArcMap data frame to the coordinate system to the largest raster data in the map.
* 	When raster imagery is being projected on the fly, it contributes to slower performance. Vector data projects on the fly much more quickly than raster data.

**Run large process in catalog**

**Make joined field permanent and remove the join,** Joined fields slows down performance.

**If ArcMap is taking a long time to load, try renaming the Normal template.**
**Rename your Normal templates. **The normal template is the template that is automatically loaded from your user profile every time you launch ArcGIS for Desktop. It contains the UI customizations you have made, including toolbars, buttons, window placements, and more. These templates can become corrupt, so by renaming them, you will prompt the software to generate a new, default normal template. Here is how to rename your normal template in version 10: 
* 	Close Arc Catalog and ArcMap.
* 	Navigate to root %userprofile%\AppData*\Roaming\ESRI\Desktop10.3\ArcMap (*if hidden go to the Tools folder options view).
* 	Open the Templates folder.
* 	There will be a ‘Normal.mxt’ file. Right-click on that file, and rename it to something besides Normal. Then re-start ArcMap.
* 	Arc Catalog and Arc Toolbox also have normal templates. If need be, navigate to their respective folders and rename their normal templates as well.
* 	If this does not help startup then you can restore the old ‘Normal.mxt’.
* 	You can also make a default backup so you can always save most of your settings.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/templates.jpg)
 



**Minimize the number of network connections** to the server that are saved in an ArcMap document. A huge performance hit occurs if an MXD contains many network connections.

**Navigate to ArcMap > Windows > Image Analysis Window right-click on the raster and choose “Accelerate”.** Give ArcMap a few moments to pre-cache the raster and enjoy the smooth and seamless navigation (hold the “Q” button on the keyboard to pan around the dataset continuously).
* 	This does not work well with networked rasters.
* 	This process uses the graphics card for rendering instead of RAM.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/image_analysis_accelerate.jpg)




**Enable Feature Cache** from the Table of Contents > Properties.

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/data_frame_properties_feature_cache.jpg)








**Set a scale range for large vector layers.** Large vector layers are notorious for slow rendering, and appear to ‘crawl’ across the screen as they are drawn; particularly the map unit polygons. This setting can be accessed within the layer properties (see at right). An ‘Out beyond’ setting of greater than 1:250,000 is not recommended. For displaying soil data at scales beyond 1:250,000, the gSSURGO is recommended instead.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/layer_properties.jpg)





**Analyze your map**
Analyzing your map helps you to improve the drawing performance of your ArcMap documents by generating a list of potential display performance issues—much like a spell checker in a word processing program. Each problem description guides you to suggested updates that you can make to your map layer to address the issue and improve map drawing performance.

* 	Click on File >> Analyze Map (screen shot to the right).
* 	An inset window will open at the bottom of your screen.
* 	Errors and warnings give reasons why the map is having poor performance (Example below).
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/analyze_map.jpg)

There are three types of messages in the Prepare window:
<ul>
<li><b>Error</b></li>
<li><b>Warning</b></li>
<li><b>Message</b></li>
</ul> 

You can right-click each message to get a quick suggestion on how you can address that specific issue. This will also give you access to a help topic with more information, such as additional repair options. The item in bold in each list will provide the default approach for addressing each issue.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/prepare_window.jpg)

* 	As you evaluate the results in the Prepare window you have the option to address or ignore messages and warnings. If you choose to ignore, you can mark as an exception by right-clicking the message or warning and choosing Mark As Exception.
* 	Click File > Analyze Map on the main menu.
* 	The Prepare window with its list of Errors, Warnings, and Messages will be displayed.

 ![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/warning_message.jpg)

Convert floating point to integer for faster processing.
General rules
* 	Integer sums and products take the same time, divisions and modulo are three times slower.
* 	Floating-point products are twice slower than sums, and divisions even slower.
* 	Smaller is faster
* 	64 bits integer precision is really slow.
* 	Float 32 bits is faster than 64 bits on sums, but not really different on products and divisions.
* 	80 and 128 bits precisions should only be used when absolutely necessary, they are very slow.

Try not to use Personal Geodatabases (PGDB) (.mdb) format.
Display, selection, and geoprocessing issues exist when using .mdb files These issues seem to be related to performance (e.g., on machines with both spinning disks and SSDs: about 60 seconds to open a 100 record, 500kb shapefile, another 60 seconds to export (locally)) which then may or may not contribute to the overall flaky behavior that we get in the desktop (i.e., random features just not appearing in the map).
Figure to the right show time to display different file types; shape files are the slowest and file geodatabases is the quickest.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/time_traffice_adjusments.jpg)

### **Summary list of practices to do when in ArcMap.**

Many of these practices can be looked up in ESRI help if you do not know how to do it.  They are listed in order from simple to more complex.  Many of these you may never encounter using basic GIS.  Some of them may not significantly help rendering with faster SSD cards and larger RAM sized computers.

*    Less is more. Turn off all unnecessary layers 
    *      Start simple.
    * 	    Use field visibility.
* 	Use scale dependencies:
    * 	Display appropriate data for the given scale.
    * 	    Display the same number of features at all scales.
* 	Select the appropriate point representation:
    * 	    Use single-layer simple or character markers.
    * 	    Use Enhanced Metafiles instead of bitmaps.
    * 	    Use integer fields for symbol values.
    * 	    Avoid halos, complex shapes, and masking.
* 	Select the appropriate lines and polygons:
    * 	    Use the ESRI Optimized style.
    * 	    Avoid cartographic lines and polygon outlines.
* 	Use appropriate text and labeling:
    * 	    Use annotation instead of labels.
    * 	    Use indexed fields.
    * 	    Use label and feature conflict weights sparingly.
    * 	    Avoid special effects (fill patterns, halos, callouts, and back grounds).
    * 	    Avoid very large text size (60+ pts).
    * 	    Avoid Maplex for dynamic labeling (avoid over-use).
* 	Image parameters:
    * 	    Limit the maximum image size per request.
    * 	    Limit the maximum number of rasters per mosaic.
    * 	    Select the optimum resampling method.
        * 	      Display discrete data with (Nearest Neighbor or Majority)
        * 	      Display continuous data with (Bilinear Interpolation or Cubic Convolution)
    * 	    Use the optimum compression method.
    * 	    Set the optimum compression quality.
    * 	    Set the optimum mosaic method.
  *To stop ArcMap from redrawing symbology and attributes after other symbology is altered, create a 'New Basemap Layer.' After you have your symbology and attributes set, right click on the data frame in TOC and select 'New Basemap Layer,' it's similar to group layer. The layers can be dropped into this group, it will redraw them once and store this view rather than redrawing every time that a change is made. The layer can be pulled out of the group, if a change needs made. 
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/new_base_layer.jpg)
* 	Catalog parameters:
    * 	    Limit the maximum number of records returned per request (mosaic dataset only).
    * 	    Select the appropriate metadata level.
        * 	      Basic, full, or none
* 	Set the appropriate allowed fields (mosaic dataset only).
* 	Download parameters:
    * 	   Select appropriate output and virtual directories.
    * 	   Identify supported image return type.


<h3 id="C7"><div align="center"><b>Other New ArcMap functions </b></div> </h3>

1.	You can now rename and change the field’s types in the file geodatabase after the field has been created.

    * Open the feature class properties in a file geodatabase, navigate to fields and you’ll find out that you can now rename them or select a different data type.  Warning you can lose some data when changing data types.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/feature_class_prop.jpg)

2. **Export data table to Excel**
You no longer have to export the tabular data to dBase tables in ArcMap and then open them in EXCEL to save as CSV or XLS documents. Use the tool to convert the data straight to XLS! 

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/table_to_excel.jpg)









3.	**Creating PDF with location data imbedded. ** 

Next time, before exporting your map to PDF, try the following:
* In ArcMap navigate to File > Export Map
* Set the output format to PDF; switch to the ‘Advanced tab’ and make sure that the following options are selected:
* Export PDF layers and Feature Attributes
* Export Map Georeference’ Information is checked.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/export_map.jpg)

Export your map to PDF and open it in your default PDF reader (often Adobe Reader).
* In Adobe Reader navigate to Edit > Analysis Tools and enable one of the following tools:
    * The Geospatial Location tool will be displaying the coordinates as Latitudes and Longitudes as you move the cursor in the data frame.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/object_data_tool.jpg)

The Object Data Tool will show you the GIS attributes that have been embedded in the PDF document. Just double-click on the feature of interest and the attributes will show in the window on the left.
![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/make_arcmap_faster/coordinates.jpg)

Additional Resources:
[ArcMap Tips and Tricks: The 7 Golden Rules](http://gisgeography.com/arcmap-tips-and-tricks-golden-rules/)