# Introduction

This wiki page works through all the tabs explaining what the controls and parameters are. 

[TOC]


\---- 

# The main menu bar

This contains four main menu's that are used to load and save the model parameters, for what is displayed and what is saved by CAESAR-lisflood. 

### Config File

All the values that are entered into the boxes in the tabs that are first seen when CAESAR-lisflood is loaded can be saved to an .xml file (often referred to as a config file). This means you can then load up CAESAR-lisflood with all the parameters you have previously used in a simulation to save entering them all again. You can also save, or save as a new file name. 

### Top Graphics and Top Graphics II

These menu's select what is displayed on the main screen - refreshed when you choose a new option or when you click the update graphics button. They overlay each other in order.. so water will overlay DEM etc.. 

### Save Options

At the time specified in the save file interval box on the file tab, CAESAR-lisflood will save these data if checked. They include the elevation data (elev.txt) grainsize data (grain.txt) and then information on other parameters (parameter.txt) as listed. All files EXCEPT the grain file and velocity vectors are exported/saved in an ascii format - that can be read in by arc-gis (6 line header then a space separated file of columns and rows).

elev.txt and grain.txt are especially useful, as if you stop the model for some reason, you can then use these data to re-start your simulation at the point it stopped. elev.txt containing the dem, and grain.txt the grainsize information. Grain.txt is a much larger file as it needs to store the proportions of different grainsizes at every cell.

Elevdiff saves the differences between the starting and finishing DEM elevations - a DEM of difference. 

Water depths saves the water depths of each cell (with water in).

D50 saves the D50 of the surface layer of sediment. 

Flow velocity is the resultant flow velocity for each cell. 

Velocity vectors is a text file (space separated) that is in a different format from those above. It contains four columns with the x and y co-ordinates (in model space - not geo-referenced) the resultant velocity and the resultant velocity direction in degrees. 

Flow velocity and velocity vectors will contain no values if the flow only checkbox is checked. This is because the resultant velocity is calculated during one of the erosion/deposition routines. A work around for this if you are not simulating erosion and deposition is to run the model with the checkbox unchecked and set a bedrock DEM as your actual DEM - thus preventing any erosion and deposition from happening. 








# File Tab

The file tab contains the main data files used by CAESAR-lisflood for both loading and saving data. The model assumes that all files are in the same location/path as the .exe of the model itself. It is often best to locate all files for a set of CAESAR simulations in the same folder. Important note/overview: **CAESAR-lisflood requires that your language settings on your machine are set to UK/US - so decimal points "." are used instead of commas "," to deliniate decimal places.**

![](http://www.coulthard.org.uk/files/image002.jpg)

### Catchment mode - Reach mode - Stage/Tidal input

Check either depending on whether you want to run either in catchment mode (inputting rainfall to generate runoff), or reach mode (where you specify input points of water in the hydrology tab). From version 1.6 onwards you can also input stage or tidal inputs as well by checking this box and via the hydrology tab. 

### DEM data file

The file name for the main DEM used for the simulations. This is in the ARC-GIS ascii format - with 6 lines of header and then rows and columns of the elevations of each cell. CAESAR automatically reads in the number of rows and columns and the grid cell size from the header - though different values can be specified later in the grid tab. Some useful links here about the DEM: <http://www.coulthard.org.uk/discus/messages/3/8.html?1130403627> <http://www.coulthard.org.uk/discus/messages/3/16.html?1183973364>

More info on the ESRI Ascii raster format can be found here: <http://webhelp.esri.com/arcgisdesktop/9.3/index.cfm?TopicName=ESRI%20ASCII%20Raster%20format>

### Grain data file

This contains the bed and subsurface grainsize information. Typically this is used with a spun up DEM and grainsize file - where the elev.txt and grain.txt file are saved from a previous model run (see Save options above). 

### Bedrock data file

This is file of a DEM of the bedrock locations. Within CAESAR, bedrock is effectively a layer below which erosion cannot happen (not landslides etc..). This file should be in the same format, and must be the same size as the main DEM loaded. 

### save file every min and unique file name

If checked, CAESAR-lisflood will save (at the time interval specified in the box) elev, water depth etc.. files (as checked on the main menu) data with a unique file name. E.g elev.txt.1, elev.txt.2 etc.. where the number at the end of the filename is the days elapsed. This allows you to save a series of data to analyse later - e.g. cutfill on elevations to work out where erosion and deposition has happened. 

### generate time series output

All the sediment and water that leaves the RH edge of the model in CAESAR is recorded. This can be output through this file (often referred to as the catchment.dat file). The file will (at the time step specified) save a 14 columns of data as a new row on this file, with (in order from l to r) Time, Qw(actual), Qw(expected), Blank, Total sediment output in time step (m3), and the following nine columns have the volumes in m3 of sediment for each of the nine separate grain size fractions. 

Note, when you re-start caesar it will append to the end of this file if it already exists rather than over-write it. 

An example of the format from one simulation....

1 0.246501 0.143396 0.000000 3070.6651324722 687.8850932089 137.4018647618 167.5193998100 196.0247026678 222.7664300105 247.1809205251 238.1930042812 597.9409868175 575.7527303894
2 0.160645 0.141492 0.000000 205.0369111913 29.9531312490 16.8150590570 19.2673235960 21.1414087708 22.5000890314 23.1196171008 19.8632013133 40.9588352759 11.4182457971
3 0.371412 0.153383 0.000000 719.6744941264 126.2612868229 46.2901702998 55.1676403601 62.5036970671 68.0125777252 71.3109139552 63.3930660584 131.5407758233 95.1943660142
4 0.325304 0.137826 0.000000 735.3656918861 134.9147808966 46.6380494474 55.5518128030 62.9592981879 68.7594141758 72.9136054295 66.2250637648 136.4758062710 90.9278609101
5 0.400006 0.140971 0.000000 475.7563507484 54.7741422290 37.4408330885 44.8449276409 51.2563453706 56.4560469561 59.5361922476 52.9614543316 96.1659772217 22.3204316625
6 0.280945 0.176975 0.000000 2167.4833414266 636.5759255051 93.9846296377 114.0495538715 132.8966108573 150.2056967629 165.2340972349 156.0525159868 357.7999046546 360.6844069160
7 0.336077 0.132795 0.000000 672.9008025682 129.5065012508 48.1034465538 56.6034180752 63.5031650478 68.9108388752 72.8310696730 66.4344082887 129.6461203192 37.3618344844
8 0.250645 0.126601 0.000000 337.1814812325 61.9999428425 26.8789673767 31.3591301880 34.6761096784 36.9816544507 38.3740276706 33.8094940081 56.5889799118 16.5131751058
9 0.206653 0.087549 0.000000 227.4910071988 21.7952371098 20.2981040454 23.9218808642 26.8827161628 28.9780581142 29.8924124166 26.3201550583 44.2002702195 5.2021732080
10 0.336207 0.134259 0.000000 303.9976112762 33.3462991547 24.1794548895 28.8773925673 32.8666925960 35.9670453607 38.0233694175 34.3973672503 67.7492853249 8.5907047150


### Google Earth output controls

This controls the main way of saving images from the model as it operates. In CAESAR-lisflood, the graphics operate by creating a graphics file then writing that to the screen. The google earth options allow this file to be written to a folder called 'animation' in the folder that CAESAR-lisflood is running from. It will do this every time specified in the box (default 1440 min - 1 day) and give each file a different name. e.g. image1.png, image2.png etc.. It will also save a .kml file that will have the geo-referenced location (from the header in the input DEM) and details of the animation, so in google earth this can be loaded and will place your images (as a time sequence / animation) over the map where your reach/catchment is. **Note** it is important to specify a date here in the box, of when the animation starts - otherwise it will not save correctly.. The default is for UTM WGS84 - or the UK, but if you have an area outside of the UK, check the UTM box and a new series of boxes will appear to enter the correct zone. 

**Creating animations using the google earth output. ** What this does does allow you to do is create a series of graphics files of your output. You can simply look at these with any graphics program (windows defaults) by looking in the animation folder. 

We also use a (free) program called Virtualdub to join these images together to create an avi or movie file. Virtual dub is really easy to use and you can find it here: <http://www.virtualdub.org>

**A final note** If you press the graphic to google earth button, CAESAR-lisflood will output the screen image to a .png file and produce a .kml file as well. The save 

### Generate iteration output

A largely redundant function - but some information here. It was mainly used in code development for de-bugging. 

<http://www.coulthard.org.uk/discus/messages/3/95.html?1235680612>

\------ 

# Numerical Tab

![](http://www.coulthard.org.uk/files/image005.jpg)

### max # of iterations

The maximum number of iterations the model will perform before it stops. 

### Min time step

forces CAESAR to operate at prescribed time-step, useful to speed up simulations. Use cautiously but needs to be set at least 1 to prevent any numerical instabilities building up between the flow model and erosion/deposition

**For 1.2n and after** There should be no need to set this above 0 - otherwise the model will be forced to carry out less erosion than should be carried out during a time step. 

### Max time step

To stop CAESAR from running too fast and skipping inputs (e.g. a rainfall event), set this to 3600. This value will automatically be limited to the input time step (whether rainfall or from file) to prevent the model skipping or missing a point in the time series input. 

### Run time start

The time when the simulation will begin, set this to 0 unless starting half way through a run. 

### Max run duration

How long the run will last (in model or simulated time) before it stops, this corresponds to the length of your rainfall file (e.g. 1000 hrs. of rainfall = 1000 hrs. of simulated time). Open your rainfall file (catchment mode) or input data (reach)in a spreadsheet and determine how many hours of rainfall exist, input this value accordingly. 

### Memory limit

This value is a purely computational one, but it can affect the size of the program when it first runs. CAESAR stores values for elevation,discharge etc in a series of large arrays (a matrix of numbers). For the grainsize part of the model however, this means that there are 10 numbers stored for each grid cell, for each active layer. So, 10 numbers, 10 active layers, and 100 000 grid cells = 10 000 000 data points. In a catchment model, many (most) of the cells are hill slope cells, so require none of the grainsize calculations carried out by the fluvial erosion and deposition terms. Memory limit determines the size of the array that holds the grainsize values. When it is set to 1 it means that there are as many places in the grain size array as there are grid cells. When set to &gt; 1 it means that the array is not large enough to cope with all cells having grainsize values. The catchment you are simulating is small, so set the memory limit to 1. 

\---- 

# Sediment Tab

![](http://www.coulthard.org.uk/files/image009.jpg)

### grain size data and proportion

These textboxes contain the grain size characteristics used by the model. There are nine grain sizes available. All units are in meters, and the first column contains the size of each grain size, the second column contains the initial proportion in each size fraction – as a fraction of 1. . 

### suspended sediment and fall velocity

Checking this box will treat this grain size as suspended sediment. Designate the falling velocity for this fraction. Only one suspended fraction is allowed at present. 

Fall velocity will control how rapidly sediment drops out of the water/sediment mix, and is largely controlled by grainsize. You can calculate an approximate fall velocity using tools such as this website, <http://www.filtration-and-separation.com/settling/settling.htm>

### Wilcock and Crowe or Einstin sediment transport law

For all cells with a flow depth, fluvial erosion and deposition is calculated using either the Einstein-Brown or Wilcock and Crowe formulation, and applied to 9 different grainsizes embedded within a series of active layers. This allows bed armouring effects and the development of a limited stratigraphy. 

### Max velocity used to Calculate Tau

A value can be set (default 5) for the max velocity that can be used to calculated sediment transport. This is rarely used, but sometimes needed in very steep slopes. 

### Max erode limit

This specifies the maximum amount of material that can be eroded or deposited within a cell. This parameter prevents numerical instability caused by too large amounts of material being moved from cell to cell. It also controls the time step, which is restricted to allow this value (as a max) to be moved from one cell to another. Set Max erode limit to 0.01 for 10m dems or less, can be set slightly higher for larger DEM's. 

### Active layer thickness

The thickness of a single active layer. CAESAR has a series of active layers that represent bedload, surface layers and subsurface layers. Normal range for this parameter is 0.1 to 0.2 and it MUST be at least 4 times the max erode limit. 

### Proportion to be recirculated

When operating in reach mode this is the proportion (0-1) of sediment that exits the RH side of the DEM that is fed back in to the reach inputs if the re-circulate check box is ticked during runtime. 

### in channel lateral erosion rate

A new parameter for CAESAR-Lisflood. Put simply, this parameter controls how fat or thin the channel is - it represents how cohesive or not the sediment is. If sediment is loosely packed and unconsolidated, then it is readily eroded, laterally transported (within the channel) and results in a shallow wide channel. If it is more cohesive, harder to move laterally then a narrower deeper channel results. Larger values of this parameter result in wide channels, smaller narrower. Numerically, this parameter will move sediment laterally from a cell (a) (that is underwater) to a reciving cell (b) cell based on the amount eroded (E) that iteration by the receiving cell multiplied by the lateral parameter L and the slope between the receiving cell and the giving cell. 

dZb = Eb L (Za - Zb) /dx 

where Z is cell elevation and dZb is the change in elevation of the receiving cell, dx is the grid cell size. This addition is required (and seen in other models) to reduce the positive feedback where erosion focuses more flow on that cell, which causes more erosion etc.. leading to single thread deep channels. Another analogy is that this is equivalent to lateral collapses of the bed when there is scour. At the heart of the formulation is the (observed) idea that as you erode from one part of the channel a small amount of the channel next to that part will move/slide into the part eroded. 

Typical values: 10-20 seems to work as a good starting point well for most river types - you may want to try smaller values for narrower channels or larger for wider shallower. 

watch an explanation here: <http://www.showme.com/sh/?i=24567>

### lateral erosion check box

Selects whether or not bank erosion can occur - as differing from lateral erosion within the channel (above) 

### lateral erosion rate

Lateral erosion is fully integrated within CAESAR-Lisflood though it may be slightly faster to run the model without this option (if required). A check box switches lateral erosion on or off. The rate of lateral erosion is calculated by the radius of curvature, that is done according to the edge counting method described in Coulthard and Van de Wiel, (2007). 

**The below is the method used in 1.2n**

rate of lowering of bank cell = (1/Ca) x Tau x LateralErosionRate x Time 

Where Ca is radius of bend curvature (in m), Tau is the shear stress of the cell adjacent to the bank, and lateral erosion rate is the rate specified in the box on the form. Time is in seconds. Material removed from the bank cell is added to the cell adjacent to the bank. Lateral erosion only occurs for 4 manhattan neighbouring cells. Typical values for this parameter need to really be calibrated to your field site. We have experimented with different values - and for example, 0.01 - 0.001 seems to work well for braided rivers and values around 0.0001 for meandering channels or channels with little lateral erosion. This value is grid cell independant - so rates of erosion for the same site on a 20m DEM should be the same for a 50m DEM. 

**The below is the method used in 1.1d and earlier**

The amount of lateral erosion is determined by the lateral erosion rate which is: 

dZb = Eb Ca /dx 

where Z is cell elevation and dZb is the change in elevation of the bank cell, Eb is the amount of material eroded from the cell adjacent to the bank, Ca is the radius of curvature (varying from 0 to 0.1) for the bank cell and dx is the grid cell size. 

Typical values for this parameter need to really be calibrated to your field site. We have experimented with different values - and for example, 200 to 400 seems to work well for braided rivers (maybe up to 1000) and values from 5-50 for meandering channels or channels with little lateral erosion. It is worth noting that too large values will not work as well with smaller grid cells (despite the value being divided by dx) as this can lead to too much material being eroded from one cell another, leading to some numerical instability.

### Number of passes for edge smoothing filter

The second box - number of passes for edge smoothing filter - describes how well smoothed the calculated curvature of the channels is. Values calculated by this method (edge) can displayed when the model is running with the lateral gradient display option. This will show red for the outside of bends and green for the inside. As a rough guide, this value should be set as the frequency of meanders (or distance between two meanders) in grid cell size. Too small a number will result in lumpy lateral development, too large will result in too little movement and smoothing across bends. The value has to be an integer. 

### Number of cells to shift lat erosion downstrea

The 'edge' gradient that CAESAR-lisflood uses to determine lateral erosion can be 'shifted' downstream. This allows meander bends and/or bars to migrate downstream. Suggeted values are c.10% of the values used for the above number of passes for edge soothing filter (so typical ranges from 1-5). The value has to be an integer. 

### Max difference allowed in cross channel smoothing of edge values

Having determined the radius of curvature for the outside edge of a bend, CAESAR-lisflood then needs to interpolate this value accross the channel to allow sediment to be transported or moved laterally - a lateral gradient is an alternative description. This value controls how much smoothing is carried out - so it will smooth the values until the difference between smoothing iterations is less than the value entered in this box. This means that a smaller number will result in a better smoothed cross channel gradient - or where the channel is many many cells wide the smoothing and thus lateral values span all the way accross the channel. If the value is set too high, for wider channels you may get some additional deposition in the centre of the channel. A default value is 0.0001, but if running with say 10 or more cells accross a channel this may need to be lowered by an order of magnitude. Unfortunately, this operation takes up alot of CPU time, and having too small a value can noticably increase model run times. 

\---- 

# Description tab

This simply allows you to enter text about your simulation that is then stored in the config file. This is useful if you are running multiple versions of the model and wish to keep track of what simulation is what. 

\---- 

# Grid tab

This contains some parameters used to over-ride the header info in the DEM file on what size DEM is being used. 

### override header box

If you check this you can over-ride the size of the DEM instead of CAESAR reading the values direct from the file header. 

### x, y and cell size

Enter different x, y and cell sizes if you want to over ride the header in the DEM file by checking the above option. 

\---- 

# Hydrology tab

This tab mainly deals with the input data for point sources when operating in reach mode - but also contains the box to set the m value for the hydrological model. 

### x, y, filename

For reach mode inputs: This table of inputs contains the x and y co-ordinates of input points - as well as the file that contains the input data. The X and Y go from top left hand corner and are in grid cells not m. Check off the check box if you wish to use an input. The format of the input file is the same genreated by the output file - that is a text file with 14 columns of data in each row (with each row one input time step). 

The colums are (in order from l to r) Time, Qw input, Blank, Blank, Blank, and the following nine columns have the volumes in m3 of sediment for each of the nine separate grain size fractions.This is in m3 per input time step. 

The time step of each line of this input file is specified by the input data time step box below. 

In the same format as the time series out: 

https://sourceforge.net/p/caesar-lisflood/wiki/Tab%20Parameters%20%28description%20of%20model%20parameters%29/#generate-time-series-output

Examples are also found in the reach mode quickstart example files. 


### Divide inputs by

This allows you to divide the inputs, so if you have one input file that represents the discharge from a gauging station (for example) you may want to spread the inputs out over 3 or 4 cells (to prevent incision on just one point) and can use the same file for all inputs but divide by the number of input points. 

### input data time step

As described above 

### 'm' value

For catchment mode this is an important variable as it controls the peak and duration of the hydrograph generated by a rain event. It is the same as the 'm' value in TOPMODEL, that CAESAR-lisfloods hydrological model is based on. Typical values for m are from 0.02 (low - meaning low flood peaks and long duration hydrographs) to 0.005 (higher, flashier peaks) and examples of values used can be found in the CAESAR and TOPMODEL literature. 

#### Some examples of literature collating TOPMODEL m values:

Beven, K., 1997. TOPMODEL: a critique. Hydrological processes, 11(9), pp.1069-1085.

Beven, K.J., Kirkby, M.J., Schofield, N. and Tagg, A.F., 1984. Testing a physically-based flood forecasting model (TOPMODEL) for three UK catchments. Journal of Hydrology, 69(1-4), pp.119-143. **Note: 'm' values given in mm, rather than meters in this paper**

### Rainfall data file

This file is for catchment mode, and is the rainfall input for the hydrological model. It is a text file with a number on each line where the number corresponds to the rainfall rate in mm - the rate (as in the time between each number is specificed in the next box. 

### Rainfall data file time step

As above, the time step of rain input data - in Min. 

### Spatially Variable Rainfall

Click the check box and two options appear 

Hydroindex is a file in the same format as the DEM (arcgis ascii file) that contains an integer number that corresponds to different zones of rainfall. IE if your catchment has two areas covered by different rain gauges then you can have 1 for each dem cell for gauge 1 and a 2 for gauge 2 etc… so in this case (2 gauges or 2 cells if you’re using radar data) you would have 2 rain cells. 

Then in the rainfall data file, instead of having one column of rainfall data (in mm/hr) you add 2. It then uses the rf data from col 1 for area 1 and col2 for area 2 etc.. 

### Stage/Tidal input variables

A boxed off section containing the values required for stage/tidal inputs 

### x - y boxes

These four boxes contain the xmin, xmax, ymin and ymax co-ordinates deliniating an area within which the stage/tidal inputs will be added. For all cells inside (and including) these cells the water elevations will be set to the values defined in the input file for the stage data (see next para). 

### file name

This contains the file name for a text file that contains the stage/tide data. This file should be a text file with one floating point value for each line that is the stage or tide height. That is the elevation of the water surface. The format of the file is the same as the rainfall file. 

### input data time step

This is the time step for which each line of the above tide/stage input file represents. 

\---- 

## Vegetation tab

This tab contains parameters relating to the vegetation parameterisation within CAESAR-lisflood. This is largely based around restricting erosion - that is vegetation acting to prevent or restrict erosion happening. 'Vegegation' is not a specific plant, bush, grass or tree, but is concerned with how vegetation in general will impact on erosion and deposition within the channel - how it affects fluvial processes. 

### Grass maturity (growth rate)

This is the speed in which vegetation reaches full maturity in years. Maturity varies from 0 to 1. So if the growth rate is set to 1, after 1 year the maturity will be 1 etc.. 

### Vegetation crit shear

For 'normal' bed erosion, this is the value above which vegetation will be removed by fluvial erosion. So if set low, vegetation is easily swept away - set high it is more resistant. 

### Proportion of erosion that can occur when veg grown

This parameter determines how vegetation maturity affects the (1) in channel lateral erosion rate and (2) the lateral (e.g. bank) erosion rate. If set to 0 then when fully grown there can be no erosion using these two methods. If set to 1, then vegetation will have no effect and erosin will occur whatever. If set to (say) 0.5, this means that when vegetation is fully grown (a maturity of 1) then 0.5 or 50% of normal erosion by (1) and (2) will be allowed. This changes according to the maturity, so if the maturity is 0.5, then the amount allowed to be eroded will be 0.75 etc.. (e.g. the amount allowed by vegetation will range from 1 to 0.5). Similarly, if set to 0.1 then the amount of erosion allowed will vary from 1 (with veg maturity of 0) to 0.1 (with a veg maturity of 1). 

\---- 

# Slope Processes tab

This tab contains the parameters used to control slope processes within CAESAR-lisflood. 

### creep rate

A simple diffusive soil creep function using the following equation: Slope*Creeprate*Time(years)/Cellsize. This will tend to lead to erosion on steeper slopes, and the rounding off of sharper features in the terrain. Typical values are 0.0025. 

### slope failure threshold

The angle in degrees above which landslides happen. 

There is also a check box here for a dynamic slope failure threshold, that varies according to j_mean (a CAESAR variable that corresponds to the soil saturation). This is still under development by Katharine Welsh and Richard Chiverrell. 

### Soil erosion rate

This function is an adaptation of USLE type approaches, where soil erosion is a function of the slope length, slope and a series of coefficients. The value in the box is a variable that forms part of the equation shown in the tab. Notably the slope length is derived by the square root of the drainage area at a point (drainage area0.5). There are no suggested values for this function - it works - as in it leads to erosion more at the base of slopes, but has not been calibrated or tested against field data to date. 

### soil erosion varies according to j_mean

This is an experimental function that relates the soil erosion rate to the saturation as well. Untested. 

### SIBERIA sub model

This allows the SIBERA LEM to be run either instead of CAESAR or along side it. If you wish to run just the SIBERIA model then de-select the check boxes for both reach and catchment model in the file tab. Again, untested, refer to SIBERIA literature for value meaning and likely values. 

\---- 

# Dune model tab

Some development work on integrating Aeolian processes ---- 

# Flow model tab

![](http://www.coulthard.org.uk/files/image011.jpg)

### input/output difference allowed

'Input - output difference allowed' is a value (in cumecs) which is used to speed up the model operation. Whether running in reach or catchment mode, CAESAR-Lisflood will calculate what water discharge should be coming out of the model. If the discharge coming out is equal to that being added, then we can assume the flow model is running in a steady state. If so, we can then detach the time step of the flow model from that of the erosion and deposition model and allow the time steps to extend to that determined by erosion and deposition. This allows the timestep to increase from c.10 seconds to up to 30 min during low flow times. The value of 'Input - output difference allowed' is the difference in cumecs between the input and output that is acceptable to allow the model to run in this faster mode. As a rule of thumb, it could be set to be close to a low flow value or mean annual flow. CAESAR-Lisflood will shift automatically between these two modes of operation and it results in much faster operation, especially during low or static flows. 

### Min Q for depth calc

This is a threshold above which CAESAR will calculate a flow depth when running in CATCHMENT mode. If this is not set, then it wastes time calculating flow depths of fractions of a mm which will not cause any erosion or deposition. This variable dependent upon grid cell size, and as a guide set this parameter to 0.1 per meter cell size For example a DTM with 10m cell size will have a Min Q of 0.1, and a DTM with 50m cell size will have a Min Q of 0.5. 

### Box right of above

This box immediately to the right of Min Q is the max Q for depth calc. This can be important for the hydrological model - which will add water for every cell greater than Min Q - but less than the limit set here. In other words, reducing this value will force water to be added more in the headwaters rather than progressively down through the catchment. 

### Water depth threshold over which erosion will happen

Flow depth at which CAESAR starts to calculate erosion in m, normally this is set this to 0.01. Smaller values have been used on very high resolution DEM's and larger values on very large grid cells (e.g. above 50m). 

### Slope for edge cells

'slope for edge cells' is the slope for the exit cells on the far right hand side. Lisflood-FP requires a slope for these cells in order to calculate a water depth and thus flow out from the model. This is actually quite important in controlling the erosion and deposition that occurs along the far right hand side of the DEM. Set too low and you will get deposition, too high and scour heading back upstream. To set this value, calculate the mean valley floor (near channel) slope for the channel near where it exits. 

### Evaporation rate

Evaporation rate in m/day. 

### Courant number

#####Note: updated June 2016 - Courant number should NOT be less than 0.3 (previously stated 0.2)

Courant number' is a value that controls the numerical stability and speed of operation of the flow model. More details can be found in Bates et al (2009). It should only range between 0.3 and 0.7. Higher values increase the model time step but are more unstable. Stability and thus values also depends upon the grid cell size. Larger cells (e.g. 20m, 50m+) can take values of 0.7, smaller cells (e.g. 2m) may need the smallest value (0.3). Stability is also linked to the erodelimit value (sediment tab) which controls the amount of sediment that can be eroded or deposited from a cell. Reccomended values are 0.7 for 50m dem, 0.4 for 10m or less etc.. 

### hflow threshold

This is a parameter in the Lisflood FP flow model. It relates directly to the hflow parameter in papers describing the Lisflood FP model. hflow is the water surface elevation between two cells. A threshold (this value) is usually used to prevent the flow model from trying to move water when there are very small gradients between cells. A good default value is 0.00001 (the units are in m). 

### Frounde number flow limit

If too much flow is allowed between cells per time step, then this can lead to checkerboarding effects - which can also be controlled by lowering the Courant number above. In addition CAESAR-lisflood can be set to prevent flows exceeding a froude number (specified in this box) passing between cells. The default value is 0.8 resulting in sub-critical flow - it can be set higher if you like and in many circumstances works fine at 1. You may want to use lower values (e.g the default or possibly even lower) if working with deep flows (including lakes) at fine grid cell resolutions. 

Of course restricting the flow according to froude number has the knock on effect of reducing the speed of a flood wave moving through a reach - can also cause raised water depths and can reduce erosion rates. 

### Mannings n

The Roughness co-efficient used by the flow model of CAESAR-Lisflood. Look up suitable values: http://www.fsl.orst.edu/geowater/FX3/help/8_Hydraulic_Reference/Mannings_n_Tables.htm

### Spatially variable Mannings n

This enables mannings n to have different values for different grid cells. Check the box and you can then enter a file name for a file that contains the different n values. This file is in the same format as the DEM file (and must have the same extents/header) with the values correspondiing to the n value for each cell. 
