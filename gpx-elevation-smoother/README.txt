gpx-elevation-smoother
=====================

The GPX elevation Smoother lets you apply a few different "smoothing" algorithms to a GPX file for riding the route on a trainer.
The resulting GPX file can be saved to a file and then imported back into your track trainer software.
The smoother is written in html, javascript, and css and does not require a server to run.

Smooth - uses a simple box-score smoothing to smooth the elevation over a given number of points.
Set Slope Range - lets you set the maximum and minimum slope (this what I usually use)
Flatten Values - lets you set the maximum change in slope between any two points.
Elevate Values - Shift in meters up or down the elevation values

The original and resulting elevation and slope are plotted on a chart.  
The route can be zoomed to select only a portion of the ride to smooth.

Slide the triangular handles on the smaller graph to select only a portion of the ride to smooth. 
This allows you create a ride similar to a Slope-Distance Catalyst ride. 

The code for the GPX Smoother is now on github at https://github.com/itasterix/gpx-elevation-smoother