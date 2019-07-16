# **Table of Contents**
<div align="left"><a href="#C1">1.	Collector and Survey123 </a></div>
<div align="left"><a href="#C2">2.	Collector Tips</a></div>
<div align="left"><a href="#C3">3.	Survey123 Web Wizard</a></div>
<div align="left"><a href="#C4">4.	Survey123 Connect Settings</a></div>
<div align="left"><a href="#C5">5.	Requirements for ArcGIS Online (AGOL)</a></div>
<div align="left"><a href="#C6">6.	Getting Started</a></div>
<div align="left"><a href="#C7">7.	Survey123 Tips</a></div>
<div align="left"><a href="#C8">8.	Survey123 Connect Setup Column Tips</a></div>
<div align="left"><a href="#C9">9.	Tile Package Kreator</a></div>
<div align="left"><a href="#C10">10.	Links</a></div>

<div align="left"><h3 id="C1">Collector and Survey123 </h3></div>
Soil Scientist have used ESRI’s <a href="https://www.esri.com/en-us/arcgis/products/collector-for-arcgis/resources">Collector</a> and <a href="https://www.esri.com/en-us/arcgis/products/survey123/overview">Survery123</a> Apps for collecting data in the field. The apps work on iOS, Android, and Windows 10 smart devices. The Collector App provides the ability to collect and update information in the field as a point or line feature class.  It also has the ability to take data offline, when all feature layers and maps are marked to sync offline. Survey123 is designed to answer survey questions, it can include one geopoint location. It can be setup to select prepopulated answers and only show options based on your answers to previous questions. The survey data can be submitted as completed or saved and submitted at the user’s convenience. The point feature class can be added to the Collector app to use in conjuncture together. The feature layers can also be added and edited, if necessary, in ArcMap or ArcGIS Pro. 

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/survey123_collector/Collector_Survey123.jpg)

<div align="left"><h3 id="C2">Collector Tips</h3></div>
<ul>
<li>Soils layer can be added to an AGOL map to use in Collector. Add soils via using the <a href="http://casoilresource.lawr.ucdavis.edu/soil_web/kml/SoilWeb.kmz">SoilWeb Earth KML </a> file from <a href="https://casoilresource.lawr.ucdavis.edu/soilweb-apps/">SoilWeb</a>.</li>
<li> There is also a soil feature layer called: <a href="http://www.arcgis.com/home/item.html?id=76127121b50247a49234ca46068b574a#overview"> Soil Data Mart Data Access Web Map Service </a> accessible on AGOL.</li>
</ul>

<div align="left"><h3 id="C3">Survey123 Web Wizard</h3></div>
A survey can be created in Survey123 web wizard or Survey123 Connect software. There is a list of common questions to choose from. Questions can be added to the form and modified for convenience. Some options include Single line or Multiline text, single or multiple choice, dropdown, date, and image attachment. There are also several themes to choose from. Some analysis options with each question on the website include, histograms, bar or pie charts, and maps. The data tab shows a map and attribute table with options to download CSV, shapefile or file geodatabase. 

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/survey123_collector/S123_web_resize.png)

<div align="left"><h3 id="C4">Survey123 Connect</h3></div>
It’s best to create the form in <a href="https://www.esri.com/en-us/arcgis/products/survey123/resources">Survery123 Connect</a> verses on the website, so that calculations can be added. It can also be set to calculate the latitude and longitude from the geopoint. It uses excel to create the form. It has worked best to only make the form display only what the user will enter in the field. The other information can be entered in office. Those columns can be hidden until they are exported out to excel. Another option is to create a feature class in ArcGIS with all the columns and domains, upload to AGOL, and use the Feature Service option when creating a New Survey in Survey123 Connect. It will use automatically add all the column information with the dropdown domains. Then, that feature service can be used in Survey123 and Collector.  

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/survey123_collector/survey123_excel_calculations_resize.png)

Collector and Survey123 provide a way to collaborate and share data utilizing ArcGIS Online.  These could be used for collecting transect, pedon, or OSD data. They could also be used for capturing location of water data loggers and metadata information or issues in the field that could be used for a future project. 

<div align="left"><h3 id="C5"><b>Requirements for ArcGIS Online (AGOL):</b></h3></div>
<ul>
<li>	ArcGIS online user account </li>
<li>	Phone or tablet with wireless accessibility, if in the field – ability to work offline with the Collector App</li>
</ul>

<div align="left"><h3 id="C6"><b> Getting Started:</b></h3></div>
<ul>
<li> Download the app </li>
<li> Login to the app </li>
<li> Download the map or survey onto the smart device </li>
</ul>

<div align="left"><h3 id="C7"><b>Survey123 Tips:</b></h3></div>

![](https://github.com/ncss-tech/geo-pit/blob/master/wiki_pictures/survey123_collector/S123_gps_locator_resize.png)

<div align="left"><h3 id="C8"><b>Survey123 Connect Setup Column Tips:</b></h3></div>
<ul>
<li> add - now() - to default column for date/time</li>
<li>add - property("username") - to calculation column- auto fill when signed in </li>
<li> can read a barcode</li>
<li> extract information from the geopoint - enter in calculation column - for latitude or longitude - pulldata("@geopoint", ${location}, "y or x") </li>
 <dd>o pulldata("@geopoint",${geopoint},"y")</dd>
 <dd>o pulldata("@geopoint",${geopoint},"x")</dd>
 <dd>o pulldata("@geopoint",${location},"horizontalAccuracy")</dd>
 <dd>o pulldata("@geopoint",${location},"UTM.zone")</dd>
 <dd>o pulldata("@geopoint",${location},"UTM.zone")</dd>
 <dd>o pulldata("@geopoint",${location},"UTM.text")</dd>
 <dd>o pulldata("@geopoint",${location},"UTM.easting")</dd>
 <dd>o pulldata("@geopoint",${location},"UTM.northing")</dd>
 <dd>o pulldata("@geopoint",${location},"DD.text")</dd>
 <dd>o pulldata("@geopoint",${location},"DMS.text")</dd>
 <dd>o pulldata("@geopoint",${location},"DDM.text")</dd>
<li> convert inches to centimeters - 2.54*${column_name}</li>
<li> set domain drop down columns "appearance" column to 'minimal'</li>
</ul>
<p>
If there are any issues signing into Survey123 Connect, search for 'Credential Manager'.Click on 'Windows Credentials'. Find the 'Survey123...,' click the down arrow, and click on 'Remove'. </p>

<div align="left"><h3 id="C9">Tile Package Kreator</h3></div>
<p>
Map Packages can be created with <a href="https://github.com/Esri/TilePackageKreator">Tile Package Kreator</a>. The map packages can be loaded on a smart device to provide functionality in the field without service for Survey123 and Collector. Also, requires <a href="https://www.esri.com/en-us/arcgis/products/appstudio-for-arcgis">AppStudio for ArcGIS</a> to be installed. Probably, could just create the packages in ArcGIS Pro.
</p>

<div align="left"><h3 id="C10">Links</h3></div>
<ul>
<li><a href="https://new.cloudvault.usda.gov/index.php/s/62nTxc9EKXqyrKf"> Survey123, AGOL, & ArcMap</a></li>
<li><a href="https://community.esri.com/groups/survey123/blog/2015/09/04/survey123-collector-and-geoform-a-quick-comparison">Survey123, Collector and GeoForm (a quick comparison)</a></li>
<li><a href="https://www.youtube.com/playlist?list=PLUGXHxi9WMNJRwThekotVcxbZVdCAtWq-">Survey123 YouTube </a></li>
</ul>

<a href="mailto:alena.stephens@usda.gov?subject=Survey123 and Collector!">Send Email </a> for any suggestions or tips. Thanks.