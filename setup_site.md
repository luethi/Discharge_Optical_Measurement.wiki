# Setting up a Discharge site



app, keeper, multi view? how to choose.

## Placing Markers

Both, the Discharge App and the DischargeKeeper need to know where your camera is located and how much it is zooming into the scene. For the app this is done via 4 markers, 2 on each side of the river. The rest is done via additional smartphone senors. 

For the DischargeKeeper it is enough to have 2 permanent markers on the far shore and to know the exact camera position.

The markers should be positioned on the outer corners of your view, but not too close, such that after small camera movements still all markers are visible.

The markers should be permanent, visible in different light conditions and vandalism proof. The first points are technical, but the last one is very much dependent on the local constext. As a rule of thumb we have learned that the community should know what these markers are used for, and better even the community should be involved.

Very often it is a good solution to spray or paint the markers onto the wall or rocks of the channel/furrow. If there is onyl earth the markers can be burried rocks, or poles, or cemented poles. As colors a good choice is some dark (black) background and some bright (white) clear feature, like a cross or a circle. The scale of the features can range from 5cm on a distance of 2m to 50cm on a distance of 20m.

SUPPORTING FIGURE

### Special things for multi-view camera setups

Essentially level view needs to be marked like normal, but for other views it is enough to have to additional points, such that together with level views they span a volume rather than only a plane. The camera internalt PTZ measures are then enough to determine the camera angles from within the DischargeKeeper (NOTE: NOT YET ACCOMPLISHED!!!)

**The Software DischargeKeeper allows to define where the views look and it produces the PTZ information that is fed automatically to the cameras.(NOTE: NOT YET ACCOMPLISHED!!!)**

To measure in the markers position, there are essentially three options, explained below. The coordinate system that is used for Discharge App and DischargeKeeper is always the follwoing. x: parallel to streamwise direction, looked from the camera x is going from left to right. y: spanwise direction accross the river starting from the camera. z: vertical, from bottom into the sky.

## Measuring Markers 

1. markers on a horizontal plane

The markers have a known distance to a regular profile (rectangle, parabolic, semicircle, trapezoidal)

SUPPORTING FIGURE

2. Inter distance of markers

The markers inter distances can be measured somehow and the position to a regular (rectangle, parabolic, semicircle, trapezoidal) channel shape can be given. The assumption is that y=0 is in the middle of the channel and all the markers are on the plane z=0.

3. Free situation

Both the markers and the crosssectional profile are free, i.e. the x,y,z positions of the markers need to be measured as well as the y,z cross sectional profile. The exact reference of the markers to the cross section is crucial, otherwise an exact determination of the water level will not be possible

### Measuring Markers with Leica Disto 910

Since the free situation is the most general, we will expand on it a bit more. We recommend to measure the marker position with a Laser device, like e.g. the Disto 910 by Leica. Using this device, which is still relatively cheap (2000$), allows to measure from one tripod position directly an arbitrary number of positions with their x,y,z coordinates. The triangulation is performed internally and for each measured point an image is stored for later reference.

We learned that the usage of a GPS system is generally not reliable. GPS and DPGS are extreemly accurate O(mm), but only in ideal conditions. River sites however are generally NOT ideal for GPS measurements; very often there is metallic bridge, a gorge, a forest or other disturbing objects close by.

In the 3d modus the Leica device takes the first two points to define the x direction. In the field the x directions generally is not obvious. Over the years we learned that best practice is to simply shoot a series of 3-5 points along the water line of the far shore. During analysis this set of point will show to what degree the chosen two points are representing the best estimate for the x direction.

SUPPORTING FIGURE

A typical sequence for measuring markers with the Leica Disto can be as follows:

1. choose a good point for the Leica tripod, ideally on a rock. From this point you should see poth waterlines and all markers (for DischargeKeeper also the camera position). None of the points should be lower than ca. 50deg below the horizontal, as this is the limit for the device.

2. Shoot 2 points at the far shore right at the waterline, which are far apart and which are representing to a good degree the streamwise direction. Shoot first the LEFT point and then the RIGHT point. It is important! Then shoot an additional 3 points along the waterline. Make sure those waterline points are from a segment for which your crosssectional profile is valid! 
NOTE: it is not always obvious how to choose such 2 reference points. So we have to consider to option to rotate our points around z-axis, after the Disto measurements.

3. Shoot all marker positions

4. Shoot the positions from which the crosssectional profile is defined.

5. (if possible, it will greatly facilitate the next steps) Shoot 2 positions at the closeby shore line right at the waterline.

6. Shoot the camera position.

7. To do all that we do not recommend to use the Leica App or the WLAN feature. It is not generally stable and can faile at random in the field. Use the USB wire fro data transmission AND DO THIS ON SITE for immediate verification. To process the Disto 3d_xxxx.dxf file use the script Disto2Markers or the built in function (NOT YET ACCOMPLISHED) from the DischargeKeeper.

The function Disto2Markers allows you to choose an intelligent offset for x,y,z. Generally you are free to choose whatever, but it has prooven convenient to stick with the locally existing frame of reference for y and z. Disto2Markers function allows you to choose 2 angles: rotatoin around z and rotation around y. z rotation may be necessary if you have measure from the other side than the camera will be looking. y rotation is necessary whenever the slopw is significantly different from 0 Deg.
For the x,y,z offset PLEASE! use the following conventions:
x: the camera x-pos will become 0.
y: choose it such that the waterline points sit right on the cross sectional profile in the y-z plot
z: choose it such that the waterline points have a z-coord equal to the official waterlevel, whatever reference that might have. 

VERY IMPORTANT: Disto2Markers is iterative. After Disto2Coord, please run the DischargeKeeper with a movie taken at the same time as the calibration was made. See what the best method for level detection yields. This will be either 'mirror' or 'texture'. If the detected level is higher than the official value by dz, go back to Disto2Coords and subtract from the z-offset value dz, i.e. z_off_new=z_off - dz.

SUPPORTING FIGURE


## Setup Camera

Robin: Erfahrungswert Stromverbrauch Kameras, PTZ>bullet etc... Heizen, nicht heizen.

when multi views, when mulit cams!!!!

fps, need some app verification about frame rate, blame IP cams, but cheap

## IR or LED beamer

## PC+DischargeKeeper Software

The DischargeKeeper Software

