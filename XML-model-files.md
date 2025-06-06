The information needed to build the *.configuration file needed to process the static and dynamic according to a specific model are stored in the following XML files:
* <model_name>.markerlist
* <model_name>.coord
* <model_name>.kinematics

Shall the model foresees the use of a marker-equipped pointer to calibrate points relative to a cluster of markers, the *.configuration file contains the information of which pointer should be used and the calibration object is defined in a Wands.calobj XML file (already in the main directory of the OlympiaConfigurator software).
The following sections will show their contents and structure. It is worth underlying that, should the Reader want to use the codes provided along with this manuscript to apply any other model, changing the content of the XML files will suffice and allow for computing the kinematics according to any other marker-based model.

The model definition files containing the definitions given in the present manuscript and Supplementary Materials are named:
* Olympia.markerlist
* Olympia.coord
* Olympia.kinematics
