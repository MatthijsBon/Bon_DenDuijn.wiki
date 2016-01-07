Provide simple step by step instructions on how to use the plugin.
Start with details for loading the scenario, and setting it running.
Give an example of one task that demonstrates the plug-in use.

### 1. Open project file
To get all styles and data right, open the project file located in the folder sample_data with QGIS.

### 2. Enable plugin
In QGIS select Plugins > Manage and install plugins... > Search for 'HARRY' > Check plugin.

### 3. Use the plugin
Open the plugin from the menu toolbar. 

##### 3.1 Input Tab  
1. Specify transit layer (Transit_stops)
2. Specify building layer (Building_Centroids)
3. Specify neighborhood layer (Neighborhoods)
4. Specify usergroup

##### 3.2 Data Tab  
1. Click the button "Check need for public transport"  
_Optional: show one of three layers (Buffers, Accessibility, Lack of Accessibility)_
2. Provide a name for the shapefile which will be created in the textbox
3. Specify maximum number of nodes to be added
4. Add nodes
* (Specify the type of node to be added)
* Click anywhere on the canvas to add a node
* Specify the attributes in the pop-up window  
_Repeat above steps for every node to be added_  
A shapefile (.shp) is created with the name specified in the the textbox. This shapefile is saved in the /sample_data/scenarios/ folder.
5. Click the button "Recalculate accessibility" to recalculate the need for public transport with the newly added nodes.

##### 3.3 Reporting Tab  

