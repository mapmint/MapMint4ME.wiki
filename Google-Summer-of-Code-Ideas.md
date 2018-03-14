# MapMint4ME: GSoC Ideas 2018

***

![MapMint4ME logo](https://github.com/omshinde/MapMint4ME/blob/gsoc-2017-camera/examples/images/MapMInt4ME_logo.jpg)

**MapMint4ME** is an Android application to record your data on the field. MapMint4ME is an Android application for [MapMint](http://mapmint.com/) web-mapping services. MapMint4ME gives the users capability to store data without using the internet locally. The data can be a file stored in alpha-numeric format, an audio file, a video file or readings obtained from a [Sensor Observation Service](https://en.wikipedia.org/wiki/Sensor_Observation_Service) (SOS). When the user returns back to a place with network connectivity, the recorded data can be uploaded back to the server. 

We are happy to find that you have reached here. To be a part of the MapMint community as a Google Summer of Code student, it is recommended to follow below steps:
* Read and understand [OSGeo's Google Summer of Code recommendations for students](https://wiki.osgeo.org/wiki/Google_Summer_of_Code_Recommendations_for_Students)
* Take a [tour](http://mapmint.com/en/Tour) of MapMint. 
* Enjoyed the tour? Read the idea mentioned below and understand the details

## Project Idea 1
### Supporting Other Geometries Recording

**Details:** 

The MapMint4ME holds the capability to store the position of a point feature when acquired using the Android application. This geometry information is stored in the SQLite database of the MapMint4ME. The same information can be visualized using the web-application of MapMint by transferring the corresponding feature information. 

We need to expand this idea to store **linear** as well as **polygonal** geometries information in the MapMint4ME. The features associated with these geometries would then be overlayed upon the base maps in the MapMint and MapMint4ME interfaces for visualization. Moreover, this would give users the capability to create the new line and polygon features with corresponding attributes.

**Pre-requisites:** 

A prior understanding (or eagerness to learn for some) about the following topics is required to proceed with the implementation of above idea. They are-
* Understanding of Javascript
* Understanding of Spatial databases
* Prior knowledge of GIS, and Interoperability

**Mentor:**
[Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay), [Rajat Shinde](https://wiki.osgeo.org/wiki/User:Rajatshinde)

## Project Idea 2
### This idea could be your idea. We are open to considering your proposals with your own project ideas.


***

## Archives

<img src="https://github.com/omshinde/MapMint4ME/blob/gsoc-2017-camera/examples/images/MapMInt4ME_logo.jpg" alt="MapMint4ME logo"/>   **WITH**   <img src="https://wiki.osgeo.org/images/thumb/8/8b/Osgeo-logo.png/300px-Osgeo-logo.png" alt="OSGeo logo" height="50"/>   **AT**   <img src="https://wiki.osgeo.org/images/thumb/5/50/GSoC2016Logo.jpg/400px-GSoC2016Logo.jpg" alt="GSoC logo" height="50"/>

## 2017
1. [Adding Audio, Video, and SOS input support to the MapMint4ME](https://summerofcode.withgoogle.com/archive/2017/projects/5784917489221632/) - Rajat Shinde
2. [Integrating istSOS as a data store in MapMint](https://summerofcode.withgoogle.com/archive/2017/projects/6140850555846656/) - Niroshan Sanjaya

Looking towards a great Summer with you! 
