Welcome to BreederMap’s documentation!
=======================================

This plugin allows the creation of a grid of polygons that define the
plots in the breeding trial. These polygons will be labelled
automatically with auto-increments for columns and rows. The user
needs to specify the number of columns (each tractor track) and rows
(plots in the direction of the tractor when sowing) and the
gaps between plots. The grid placement is interactive, and it is
possible to edit the vertex independently for not regular shapes. It
is also essential to define the starting plot for correct automatic
numbering.

The plugin generates two temporary layers. One polygon layer and a
point layer. The polygon layer contains the plot and has three
attributes: columns, row and num as attributes. The num attribute is a
unique identifier calculated as “column” * 1000 + “row”. The point
layer contains points extracted at the plot gaps that can be used to
calculate the ground height when calculating plot height from a DEM.

![screenshot](https://user-images.githubusercontent.com/1574585/161864654-6beb9406-2c95-4d8c-90e8-559d1ec21a7f.png)

Basic usage
===========

Start the plugin by activating the panel with the Toolbar Icon.

<img width="236" alt="toolbar" src="https://user-images.githubusercontent.com/1574585/161864741-079d7a72-d52c-4f18-8a95-ab2d62ffc85f.png">


The panel shows the primary inputs to create your grid: the number of
columns (each tractor track) and rows (plots in the direction of the
tractor when sowing), as well as the gaps between plots. Once defined, 
click on “Start”, and the grid draft will be shown on the map.

<img width="695" alt="field_layout" src="https://user-images.githubusercontent.com/1574585/161864674-e69bb470-eb49-4a78-9db6-add78fb6d1b7.png">

The placement of the grid is interactive. By dragging it to the middle of
the grid, the user can move it to the centre of the trial. Then,
rotate by clicking and dragging on the blue dot. The size can be
adjusted by dragging on the red dots. The greed dot represent the
first plot (column = 1, row = 1).

<img width="632" alt="fine_layout" src="https://user-images.githubusercontent.com/1574585/161864697-fe972f82-6e19-40a2-84be-7574a9f43c6e.png">


Once the grid is in place, it is possible to edit the vertex
independently for not regular shapes. Click on “Edit individual nodes” and 
drag the corner dots independently.

<img width="436" alt="individual_nodes" src="https://user-images.githubusercontent.com/1574585/161864908-cc974f95-a3c6-4050-ad0c-6e77b736f17a.png">


It is also essential to define the starting plot for correct automatic
numbering. By clicking on “Reverse Columns” or “Reverse Rows”, the
location of the green dot will change, indicating the initial plot.

<img width="1089" alt="reverse_row_cols" src="https://user-images.githubusercontent.com/1574585/161864775-d7489509-c338-44ac-9106-ead0fac4128d.png">


Once the grid matches the experimental layout, you can click on “Save”
to generate the temporary layers with the polygons and gap points.

The individual plots and points can be edited in QGIS as usual.

![image](https://user-images.githubusercontent.com/1574585/162413701-b58cc0a1-5709-4d7c-bd60-e72ab65e8fad.png)


Please, remember to make the layers permanent otherwise, they will be
lost when closing QGIS.

<img width="453" alt="make_permanent" src="https://user-images.githubusercontent.com/1574585/161864801-f30dc00a-9832-48d4-8338-25734d812bb1.png">

