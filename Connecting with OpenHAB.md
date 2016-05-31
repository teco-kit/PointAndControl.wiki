

#Connecting OpenHAB with Point and Control 
In this Section it will be discussed how to setup Point and Control and OpenHAB to let them work together. 
**This section is still under development**

## Webpresences
[OpenHAB](http://www.openhab.org)    
[Point and Control GitHub](https://github.com/teco-kit/PointAndControl)    

##Remarks to important Point and Control functionalities for OpenHAB purpose
- Devices are represented as virtual device objects containing
    - Device-Type
    - Name to Display to User, specified by user
    - Unique ID in the Point and Control System
    - A path to a control-site or the IP and Port of a real device or special formats for e.g. plugwise
    - A virtual form represented as one ore multiple spheres (used to select a device by pointing)
- There are two categories of Device-Types. For the connection with OpenHAB, the Type **ExternalDevice** is needed. It is used for storage of Device-representations from third-party-programs like OpenHAB
- The Controls of devices are HTML-Pages displayed in the web-browser. 
    - The control has to be created as a entity displayable by a web-browser (HTML-Page)
    - The Path of these entities have to be specified a the device-creation-rpocess of the Point and Control System

##Remarks to OpenHAB entities 
In OpenHAB exists, among others, items (entities) and sitemaps (control pages). For how to create and use them, visit the [OpenHAB Wiki](https://github.com/openhab/openhab/wiki)     

##Preconditions
- **OpenHAB** (required Data available on [OpenHAB download page](http://www.openhab.org/getting-started/downloads.html)
    - OpenHAB runtime downloaded and unpacked
    - Add-ons (Bindings) needed for the Devices to be controlled must be downloaded and placed in OpenHabs addons folder 
    - Since Point and Control and OpenHAB both use port 8080 as default, it is recommended to set the OpenHAB port to something different, HowTo presented after this chapter
    - .items-File created in the Items-Folder
    - OpenHab application running
- **Point and Control** (Data available on [Point and Control GitHub](https://github.com/teco-kit/PointAndControl))
    - Downloaded and Unpacked the Release or Clone and self-compile
    - Room-measurements and Kinect Position set up. Optionally set Plugwise Host, Port and Path
    - Point and Control-application running.

##Configure Port of the OpenHAB runtime:
- Navigate to unzipped OpenHAB core directory
- Open start.bat (if using Windows-OS) or start.sh (if using another OS) with an editor.
- Two rows are found there with the heading "::set ports for HTTP(S) server"
- Set the Ports to your liking
- *Reminder*: Point and Control runs on default also on port 8080

##Example of creating a device connected to OpenHAB and Point and Control
1.	Create an OpenHAB item and bind it to a real life object (e.g. to a Philips Hue with the ID = 1).
2.	Create an OpenHAB Sitemap with control(s) for the device you want to control or place them in an existing one. For additional behaviour specify OpenHAB rules.
3.	Open the Point-and-Control Page, press "überspringen"(skip), "Bearbeiten"(edit) and "Gerät hinzufügen"(add device). Write DeviceType: "ExternalDevice"
4.	Specify the "DeviceID" as the exact same as the "Itemname" of the item you created in step 1
5.  Specify the URL with the URL call to the fitting OpenHAB-sitemap to the OpenHAB Item with the OpenHAB app. (http://*ip*:*port*/openhab.app?sitemap=*Sitemap-Name*, IP and Port of the OpenHAB application)
6.	Specify the name you want the Device to get displayed in the Point and Control Web-app. 
7.  Create the Device by clicking "Gerät hinzufügen" (add device)
8.	Add one or more positions for the created Point and Control device
9.	Use the selection-process by pointing and clicking on a created device to select it. 
10.	When a connected OpenHAB device (like the one created in steps 1. to 7.) is hit, the URL given in the device-creation-process is called (OpenHAB App with the corresponding sitemap). 

##Alternative Method of the Branch "Repository-Extention"
The Branch Repository-Extention adds a second method to add OpenHAB "devices" and their sitemap to Point and Control. In this approach a OpenHAB instance will targeted directly and every sitemap searched vor OpenHAB items.
Each item will be translated to an ExternalDevice object and gets the first sitemap assigned it is found in. If the OpenHAB sitemaps are changed and items of sitemaps removed or added, the Devices will be updated.
The use it apply following steps: 
1. Follow the steps 1. and 2. of the Example above.  
2. In step 3. choose as Device-Type "OpenHabRepo".
3. Specify the URL with the IP and Port of wanted OpenHab-Application. (If same machine is possible: *localhost* must not be used).
4. Every found item and their its first found sitemap is included and shown in the List menue. 
5. Follow steps 8. to 10. for devices of your choosing  