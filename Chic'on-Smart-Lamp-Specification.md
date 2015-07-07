The following instructable shows how to build the Chic'on cube. But you may prefer build your own Chic'on smartlamp with more or less LEDs, better design...
As soon as your follow those specifications, it will work.

## What make a Chic'on smart lamp
A Chic'on smart lamp requires the following things:
* Physical requirements
    * At least one LED Group
    * At least one selection button
    * Status led are highly recommended but not mandatory
    * A network connection
* Software requirements  
    * Understanding and speaking the Chic'on smart lamp protocol
    * Managing a Service Table
    * An account to a Chicon application server

`Note : The Chic'on Cube is made of three LED group, a single selection button, Green and red status leds and a wifi connection. It is able to speak with the Chic'on server thanks to its Arduino UNO mother board.`  
`Note : To have an account to a chic'on application server, you can register for free at http://www.chicon.fr/ or run your own instance. Sources available here`

## Led Group Concept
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

## Service concept


## Basic Algorithm

![Basic Algorithm](https://github.com/roiKosmic/chiconCube/blob/master/wiki/chicon%20Basic%20algorithm.png)

## Adapting the code to your lamp

Once you have defined how many led Group you have and their respected type, you will have to update the initLED() fonction of the ledProcessing.ino file. And all the subfunction to make them react as they should.
<BR>
You will also need to update the MAXLED parameter on chiconWifiPWDM_NOSD.ino

## Server side updates
