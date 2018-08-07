The following instructable shows how to build the Chic'on cube.
https://www.instructables.com/id/Smart-Lamp-Chicon-Cube/
But you may prefer build your own Chic'on smartlamp with more or less LEDs, better design...
As soon as your follow those specifications, it will work.

## 1. What make a Chic'on smart lamp
A Chic'on smart lamp requires the following things:
* Physical requirements
    * At least one LED Group
    * At least one selection button
    * Status led are highly recommended but not mandatory
    * A network connection
* Software requirements  
    * Understanding and speaking the Chic'on smart lamp protocol
    * Managing a Services (Table of Services)
    * Managing Led Groups (Table of Led Groups)
    * An account to a Chicon application server

`Note : The Chic'on Cube is made of three LED group, a single selection button, Green and red status leds and a wifi connection. It is able to speak with the Chic'on server thanks to its Arduino UNO mother board.`  
`Note : To have an account to a chic'on application server, you can register for free at http://www.chicon.fr/ (deprecated please run your own chicon server ) or run your own instance. Sources available in the repo`

## 2. Led Group Concept
A chic'on Smart lamp is made of led Group.
A Led Group is made of at least one LED.

Each LED group can be of any of the following type:
* LHWTYPE_FADDING : A led group able to display all colours, plays with brightness, blink..
* LHWTYPE_TICOLOR : A led group able to act as a tricolor traffic jam light.
* LHWTYPE_BINARY : A single color group.

This three type of Led group has the following capabilities:
* LTYPE_BINARY
* LTYPE_TRICOLOR
* LTYPE_FADDING
* LTYPE_BLINKING
* LTYPE_BRIGHTNESS

`Note: The Chicon Cube has three LHWTYPE_FADDING led group. Each group is made of a single RGB led.`

The following table shows the relationship between Led Group Type and their capabilities:  

                 | LTYPE_BINARY | LTYPE_TRICOLOR | LTYPE_FADDING | LTYPE_BLINKING | LTYPE_BRIGHTNESS
-----------------|--------------|----------------|---------------|----------------|-----------------
LHWTYPE_FADDING  |      x       |       x        |       x       |       x        |       x
LHWTYPE_TICOLOR  |      x       |       x        |               |       x        |       x
LHWTYPE_BINARY   |      x       |                |               |       x        |       

`Note: The Chicon cube is made of LHWTYPE_FADDING led group, it has all capabilities.`

A Led Group is made of:
* An id : To identify locally the led group
* An hardware type : LHWTYPE_FADDING | LHWTYPE_TICOLOR | LHWTYPE_BINARY to identify type of Led Group
* A service type : LTYPE_BINARY | LTYPE_TRICOLOR | LTYPE_FADDING | LTYPE_BLINKING | LTYPE_BRIGHTNESS to identify led group type within the configured service.
* Values : to know how to display (color/bightness/blinking...)

Constant values - you must use those values
\#define LTYPE_BINARY       1  
\#define LTYPE_TRICOLOR     2  
\#define LTYPE_FADDING      4  
\#define LTYPE_BLINKING     8  
\#define LTYPE_BRIGHTNESS   16  

\#define LHWTYPE_FADDING      31  
\#define LHWTYPE_TRICOLOR     11  
\#define LHWTYPE_BINARY       25   


## 4. Service concept
A Service is an application configured for your lamp that runs periodically on the chicon application server.   
A Service is made of:
* An id : To identify locally the service
* A led Group Table: To identify which led group is linked with this service
* A run frequency (Servoce Timer) : To know when to run the service.

When a service is configured, your lamp will set the following attributes:
* Which led group are part of this service (updating its Led Group Table)
* For each Led Group part of this service, the service type of the Led Group    

When a service is run, your lamp will set the following attributes:
* Values of each Led Group configured within the service.   

Look at the [[Chic'on Smart Lamp Protocol description]] to know how this attributes values are retrieved.

## 5. Basic Algorithm
The following schematic shows the algorithm in place in the Chicon Cube. It can be reuse for your own lamp.  

![Basic Algorithm](https://github.com/roiKosmic/chiconCube/blob/master/wiki/chicon%20Basic%20algorithm.png)

* Init Phase : During that phase, your initialize your LED Groups, LED Tabs, your network connection and status lamp. 
* Main loop : This loop runs for ever.
* Config Request : If your service table is not configure, your lamp needs to ask its configuration to the Chic'on server. Look at the [[Chic'on Smart Lamp Protocol description]] for more information
* Run Service Request : If a service timer expired, it means your lamp need to run it. Your lamp will ask the server to run the application and will wait the response back. Look at the [[Chic'on Smart Lamp Protocol description]] for more information.
* Process Led Group: During this phase, your lamp go throug each service and looks at its type and values to set led group colors/brightness/blink...    

The following schematic shows how the selection button works:
![Basic Selection Algorithm](https://github.com/roiKosmic/chiconCube/blob/master/wiki/chicon%20Basic%20selection%20algorithm.png)

## 6. Adapting the code to your lamp

If you build an new type of Chic'on lamp but you keep the same core than the Chic'on cube such as:
* Arduino + wifi shield
* Status led
* Selection button

Then you only need to update few lines of code:
* Once you have defined how many led Group you have and their respected type, you have to update the initLED() fonction of the ledProcessing.ino file.
* You  need to update all subfunction of the ledProcessing.ino files
* You w need to update the MAXLED parameter on chiconWifiPWDM_NOSD.ino


## 7. Server side updates
Once you have created a new type of Chic'on lamp, you need to contact me if you want your new type of lamp work in the public chic'on server. I will need the following information:
* Lamp type name (ex : I have alreardy created the Cube and virtual lamp in v2)
* Number and type of Led Group in your lamp