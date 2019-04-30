We have used ESRI’s Collector App and Survey123 for potential use in the field for soil scientist. The apps work on iOS, Android, and Windows 10 smart devices. The Collector App provides the ability to collect and update information in the field as a point or line feature class.  It also has the ability to take data offline, when all feature layers and maps are marked to sync offline. Survey123 is designed to answer survey questions, it can include one geo point location. It can be setup to select prepopulated answers and only show options based on your answers to previous questions. The survey data can be submitted as completed or saved and submitted at the user’s convenience. The point feature class can be added to the Collector app to use in conjuncture together. The feature layers can also be added and edited, if necessary, in ArcMap or ArcGIS Pro. 

A point feature class was created in a file geodatabase with the appropriate columns names. Domains were created in the file geodatabase and linked to the columns, allowing for drop down option to prepopulate answers. Edit tracker columns were also added to track who adds points. ESRI has shared a toolbox with tools on GitHub to add columns to prepopulate data for coordinates, accuracy, altitude, latitude, longitude, and receiver name. The feature class was uploaded to ArcGIS Online using ArcGIS Pro. A map was created in ArcGIS Online for the point feature layer and soils feature class. Any existing layers can be added. Enable offline mode in the map settings. After the map is open in the Collector App, the user has the ability to add features, attribute, change basemaps, measure, and turn layers on and off. The web map can be used as a web app map in the browser on your computer or smart device. 

A survey can be created in Survey123 web wizard or Survey123 Connect software. There is a list of common questions to choose from. Questions can be added to the form and modified for convenience. Some options include Single line or Multiline text, single or multiple choice, dropdown, date, and image attachment. There are also several themes to choose from. Some analysis options with each question on the website include, histograms, bar or pie charts, and maps. The data tab shows a map and attribute table with options to download CSV, shapefile or file geodatabase. 

It’s best to create the form in Survey123 Connect verses on the website, so that calculations can be added. Another option is to create a feature class in ArcGIS with all the columns and domains, upload to AGOL, and use the Feature Service option when creating a New Survey in Survey123 Connect. It will use automatically add all the column information with the dropdown domains. Then, that feature service can be used in Survey123 and Collector.  

Collector and Survey123 provide a way to collaborate and share data utilizing ArcGIS Online.  These could be used for collecting transect, pedon, or OSD data. They could also be used for capturing location of water data loggers and metadata information or issues in the field that could be used for a future project. 

<b>Requirements for ArcGIS Online Account (AGOL):</b>
<ul>
<li>	ArcGIS online user account & added to the group </li>
<li>	Phone or tablet with wireless accessibility, if in the field – ability to work offline with the Collector App</li>
</ul>

<b>Survey123 Connect Column Tips:</b>
<ul>
<li> add - now() - to default column for date/time</li>
<li>add - property("username") - to calculation column- auto fill when signed in </li>
<li> can read a barcode</li>
<li> for latitude or longitude - pulldata("@geopoint", ${location}, "y or x") </li>
 <dd>o pulldata("@geopoint",${geopoint},"y")</dd>
 <dd>o pulldata("@geopoint",${geopoint},"x")</dd>
<li> convert inches to centimeters - 2.54*${column_name}</li>
<li> set domain drop down columns "appearance" column to 'minimal'</li>
</ul>


Map Packages can be created with ‘Tile Package Kreator.’ The map packages can be loaded on a smart device to provide functionality in the field without service for Survey123. 

Vector tile package draws and labels vector data quickly in ArcGIS Online. The current problem is that it can be the only layer in the map on ArcGIS Online and does not work with Survey123 and Collector. Hopefully, they will make it more functional in the future. It is more functional in ArcPro and works with other layers. 


* [Connecting to AGOL in ArcMap](https://new.cloudvault.usda.gov/index.php/s/62nTxc9EKXqyrKf)
* [Survey123 YouTube](https://www.youtube.com/playlist?list=PLUGXHxi9WMNJRwThekotVcxbZVdCAtWq-)
