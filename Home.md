Preparation of the software:
Run the machine and a PC connected with the data interface and the TNCserver from Heidenhaim. Install TNCremo that includes TNCServer.
Change tool and align using the Heimer 3D tool as tool 0.

The main preparation steps:
* Using the rotation of calibration spheres determine the pivot point of the machine. (Create the %FN15RUN.A file using the  PRINTREF.h tool. 
* Measure all the tools using a tool measurers for length and the MESTOOL.h and a machinable plate to measure r and length.
The main steps of machining a part.
* Align the vise using the XDIAL.h and ZDIAL.h the knowledge of the pivot point.
* Square the socket using RETIFI-h and PROFILE.H. Tilt around and rectify.
* Measure the stock using MSTOCK.h in testing mode.
* Invoke the flip tool on the apt file using the val option to update to the measured stock size.
* Set the datum and feed the positions using the DASHCOR.h (corner) or DASHCEN.h (center)
* Run clsplit on the resulting apt file. Evaluate the possible fixations and series of locations of the metrology spheres or choose different flip  setups.
* Use the calibrations spheres positions to define the angles of the table. Use the generated nnsteup.h files.
