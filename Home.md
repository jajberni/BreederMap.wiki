Welcome to the BreederMap wiki!

Breeder Map is a QGIS plug-in for creating vector layers with a grid of polygons defining the typical experimental layout of a breeding trial. 

Breeder Map is still tagged as an experimental plug-in, so if you want to install it you need to allow experimental plug-ins in QGIS.

The operation is quite simple:
1. Create an empty layer with the minimum fields (Row, Column, PlotID and experiment's name).
2. Draw the first plot of the experiment with QGIS vector editing tools.
3. Define the number of row, columns and orientation of the experiment (with respect to the geographic North).
4. Select the first plot.
5. Accept to clone the plot with the defined parameters and end up with a vector layer defining your experiment. The row, column ad PlotID fields will be calculated automatically.

##Current limitations
* There is no undo option. If you want to redo the process with different parameters, select the first plot, invert the selection, start editing and remove the selected plots. 
* When you open the plug-in, QGIS gets into the feature selection mode for selecting the plot that needs to be cloned. If you change the tool (zoom, pan, editing), you need to manually select the feature or close/open the plug-in. 
* If zonal statistics are calculated on a memory layer, QGIS will not allow exporting the layer (seems a bug of QGIS), so my advise is to save the layer to a Shapefile before doing the zonal statistics. 