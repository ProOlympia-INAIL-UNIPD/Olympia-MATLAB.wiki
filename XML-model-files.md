The information needed to build the *.configuration file needed to process the static and dynamic according to a specific model are stored in the following XML files:
* `<model_name>.markerlist`
* `<model_name>.coord`
* `<model_name>.kinematics`

Shall the model foresees the use of a marker-equipped pointer to calibrate points relative to a cluster of markers, the `*.configuration` file contains the information of which pointer should be used and the calibration object is defined in a `Wands.calobj` XML file (see also [Calibration objects XML file](#calibration-objects-xml-file)).
The following sections will show their contents and structure. It is worth underlying that, should the Reader want to use the codes provided along with this manuscript to apply any other model, changing the content of the XML files will suffice and allow for computing the kinematics according to any other marker-based model.

The model definition files containing the definitions given in the present manuscript and Supplementary Materials are named:
* `Olympia.markerlist`
* `Olympia.coord`
* `Olympia.kinematics`

## Calibration objects XML file
This file contains the definition of the calibration objects that can be used by the OlympiaConfigurator to set the reconstruction of pointed markers. The file has the following structure:

```xml
<?xml version = "1.0" encoding = "UTF-8" ?>
<calibration_objects>
    <object_name>
        <TailMarker>mkr1</TailMarker>
        <TipMarker>mkr2</TipMarker>
        <Tail2RealTip>250</Tail2RealTip>
    </object_name>
</calibration_objects>
```

The main node is “calibration_objects”, which contains the calibration object name (e.g., arrow416 and object_name). Each object is defined by:
* _TailMarker_: the closest marker to the wand handle
* _TipMarker_: the most distal marker on the wand, not necessarily coincident with the palpation point
* _Tail2RealTip_: the distance between the TailMarker and the actual tip of the wand used to palpate the points to be reconstructed.

