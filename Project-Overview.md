The concept behind our project is a personal automated security system for a room within a shared living space such as a college dorm or a bedroom within a communal house or apartment. The device has three tiers of access to the room.

The highest level is the room's owner who can open and close the door using a direct Bluetooth connection to the MBED device using the UART Bluetooth Module. The owner can connect to the module using the Adafruit app and directly open the door.

The second level of access is for trusted guests who are able to enter the room by scanning their Buzzcards on a buzzcard scanner. The scanner is linked to the owner's computer which then compares the inputted Buzzcard ID to a DynamoDB database in Amazon AWS. If the ID is in the trusted list, a signal is sent from the computer to the MBED over WiFi and the trusted guest is allowed access to the room.

The lowest tier is for untrusted guests, who can request access by using a push button which acts as a doorbell, triggering a chime from a speaker wired up to the MBED.

The device is able to operate the lock using a servo motor mounted onto the door frame and open and close the door itself using a DC motor attached to two RC car wheels.