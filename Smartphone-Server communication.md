# Communication between server and smartphone
**This page is still under construction**

## General
Commands and requests to the server are send as http-get-requests.
A request looks like following, where values in squarebrackets mark values to be filled per command or request:    
**http://[ServerIP]:[Port]/?dev=[deviceID]&cmd=[command]&val=[values]**   

- ServerIP and Port: The IP and Port of the Point and Control Server. Port default 8080
- deviceID: Id of the device a functionality will be called
- command: the command passed to the device specified by deviceID
- values: extra values needed for some commands 

## Smartphone Request values ("val")
Requests to the server are made in the format presented in the section "General". In some requests additional values are needed to fulfill that request.  
Extra values marked with &val=, have to be send as a json-serialized dictionary. For the purpose to use this dict, in Point and Control exists the JSON_ParameterReader Class.      
The Keys used till the current version are:
- **host** - the host adress of plugwise stick
- **port** - the port of the plugwise stick
- **path** - the path of the plugwise stick
- **x** - the x position of the kinect in the room
- **y** - the y postion of the kinect in the room
- **z** - the z position of the kinect in the room
- **horizontal** - the horizontal orientation in degree of the kinect
- **tilt** - the tilt degree of the kinect
- **width** - the width of the room
- **height** - the height of the room 
- **depth** - the depth of the room
- **id** - id of a virtual device representation in the Point and Control System
- **type** - the type of a virtual device representation in the Point and Control System
- **name** - the name of a virtual device representation in the Point and Control System



## Server Response
In general the server responses with a dictionary serialized to a JSON-string. The only exception is when a path/url to a web-page (e.g. for a control page) is delivered. In this case a plain URL is returned.  

A special class to wrap the dictionary exists with the Keys as constant strings and methods to set the Values to the Keys. The available keys are: 
- **cmd** - contains the command send in the request
- **success** - if the requesting functionality performed correctly   
- **msg** - multipurpouse, mostly contains messages printed to the user (default: error messages or nothing if nothing other stated)
- **vectorCount** - marks the actual number of vectors used to add a location to a device 
- **vectorMin** - marks the minimum vectors needed to add a location to a device by the current repositioning technique
- **deviceID** - the ID of a requested device
- **trackingId** - the Body-ID of the Kinect assigned to a user
- **retStr** - a general return-string to the smartphone
- **devices** - one or more devices with Name and ID 
- **deviceTypes** - types of available devices   
   

The response dictionary has at least the two Keys (Standard-Keys):
- success
- msg    
      
## Request API to Server-Functionality (no device communication)
In the following our "dev" in the Request is "server". This device is used to mark server-functionality and that no virtual represented physical device is meant. The example IP of the server is 192.168.1.1 and the Port 8080.
So the requests looks like http://192.168.1.2:8080/?dev=server&cmd=[command]&val=[extraValues].  
Commands (for cmd = ...) are strong marked and values (for val = ...) are presented explicitly.   

- **addUser**: Adds the User to the System identified by his IP-Address
    - Response: 
        - Standard-Keys
        - trackingId - if Kinect attached: Body-ID of a Kinect-Body assigned to the user  
- **close**: removes the user with his IP-Address from the System
    - Response:
        - Standard-Keys
- **list**: retrieves a list of all devices with their name and id
    - Response:
        - Standard-Keys
        - devices - a serialized array with devices represented by name and id as strings 
- **activateGestureCtrl**: If all Preconditions are met (user in Kinect view, Kinect attached and registration gesture performed), a Kinect-Body will be attached to the user and the gesture control can now be used.
    - Response: 
        - Standart-Keys
        - trackingId - Body-ID assigned by Kinect
- **selectDevice**: The pointing direction of the user will be evaluated and used by the selection-algorithm. It will be decided if one or more devices are hit. They will be returned as an serialized array containing name and ID for each device.
    - Response:
        - Standard-Keys
        - devices - a serialized array of device representations with name and id for each found device 
- **addDevice**: Adds a new Device to the System. Specifications have to be given with the Value as Parameters
    - _values_:
        - type (mandatory) - Type of the device
        - name (mandatory) - Name to display the device to the user
        - id (Obligatory with type "externalDevice", else not needed) - Unique identifier in the System
        - path (In GUI named URL) (Mandatory, for native Point and Control device-types requirements how to be written in the corresponding classes) - path to the control-page of the device or properties need to connect to it 
    - Response: 
        - msg - contains device id
- **addDeviceVector**: Adds the pointing-vector of the user to the by id specified device
    - _values_:
        - id - id of the device the pointing-vector will be used for
    - Response:
        - msg - contains a string with the number of pointing-vectors that are already added and the minimum Vektor count
        - vectorCount - current number of vectors added to the device
        - vectorMin - minimal vectors needed for successful positioning/training
- **setDevicePositions**: Repositions the specified device through the saved pointing-vectors added by "addDeviceVector"
    - _values_:
        - id - id of the device to be repositionoed
    - Response:
        - msg - contains if replaced correctly
- **resetDeviceVectorList**: Deletes all pointing-vectors of the specified device added by "addDeviceVector"
    - _values_: 
        - id - id of the device the pointing-vectors should be deleted from
    - Response: 
        - Standard-Keys
        - vectorCount: current number of pointing-vectors of the device (should be 0)
        - vectorMin: minimal pointing-vectors needed for successful positioning/training
- **deleteDevice**: Deletes a specified device from the server
    - _values_: 
        - id - the id of the device to be removed
    - Response: 
        - Standard-Keys: msg contains string for user
- **popup**: writes errors as a message to the user (used for polling) created through implicit-interaction with the system (e.g. by leaving the room)
    - Response: 
        - Standard-Keys
- **getDeviceTypes**: sends all available device types of the Point and Control-System to the smartphone
    - Response:
        - deviceTypes - array of the device-types available in the Point and Control-System
        
## Request API to Server for Device-Interaction
To interact with a specific device, in the get-request "dev" must specify a device by its ID. 

The following commands are available to devices:

- getControlPath - returns the path/url to the control-page of the device specified. Also rerouts the browser with a 301 Message to the path/url.
    - Response:
        - Standard-Keys
        - retStr - the path/url to the control
- if a deviceID is specified but "cmd" is not "getControlPath", the Transmit-Method of the Device with the ID will be called with the specified "cmd" parameter
    - Response: 
        - retStr - answer to the action