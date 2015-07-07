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

For example the Chicon Cube I have made has three LHWTYPE_FADDING led group. Each group is made of a single RGB led.

The following table shows the relationship between Led Group Type and their capabilities:
 {| class="wikitable"
|-
! Header 1
! Header 2
! Header 3
|-
| row 1, cell 1
| row 1, cell 2
| row 1, cell 3
|-
| row 2, cell 1
| row 2, cell 2
| row 2, cell 3
|}

## Adapting the code to your lamp

Once you have defined how many led Group you have and their respected type, you will have to update the initLED() fonction of the ledProcessing.ino file. And all the subfunction to make them react as they should.
<BR>
You will also need to update the MAXLED parameter on chiconWifiPWDM_NOSD.ino
