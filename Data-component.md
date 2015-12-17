Describe the rationale behind the choice of data for the given scenario.

Describe in specific terms the data component of the SDSS:
* type of data used
* input format
* data (structure) requirements
* output format
* functions created for data handling
* other packages and functions used for data handling (if any)


## Introduction  
This plugin for Qgis can provide the user with possible locations for new transport nodes. The plugin requires some data for the area you want to investigate. 

## Input Data  
The data which is required will be discussed for each data layer. Unless specified otherwise, all input data should be of shapefile format (.shp).  
* Transit Nodes 
* Building Polygons
* Neighborhood Information
* Building Centroids

### Transit Nodes  
The existing transit nodes are important, because this is the basic data needed for the transport planner. To determine a new location for a node, all existing nodes should be known. The layer should be loaded on beforehand, or can be inside a project file (.qgs). Project files can be opened using the 'Open Scenario'-button. 

### Building Polygons  
The transport planner needs to have an idea of where to place a node and having information about the urban environment is really useful. This plugin uses building polygons which have information on how many residence units are per building.  
Another way the building polygons are used is to determine the transit service heatmap. The plugin checks every building and finds the nodes within reach. The number of nodes within reach is counted and is added as an attribute to the node feature.  

### Neighborhood Information  
To provide the user with a heatmap of the accessibility, the program needs information about the neighborhood boundaries and population numbers. This information is used when checking for the best location to place a node. 

### Building centroids
For every residential building in the area, it is needed to find the centroid of that building. The building centroids are needed to provide the user with an overview of the accessibility of the area. The building centroids should have an attribute with the number of nodes within range. 
