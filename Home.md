Welcome to the malt_main_board wiki!

## Main idea

The main idea around Malt Board is to produce a modular plug-and-play board based on modules that doesn't care about specific boards or sensors.

Malt Board just care about the type of the module (Accelerometer, IR Receiver, RF Receiver, Servo Motor, Simple Brushless Motor, etc.)

### Wires/Connection
The connectors are based on USB A jacks, the first wire is positive, the last wire is negative.

The second wire (data+), when module is connected the main board, the data wire sends a HIGH signal, it is necessary to the main board identifies the new module.

The third wire (data-) is necessary to start the communication between the module and the main board.

### Protocol Draft:

From time to time the main board tries to read a digital (HIGH) signal in each output connector. When the main board reads a signal, it start to send the commands to identify the type of the module (separated with white spaces).

Example:
  ```
  Main Board sends: WHOIS
  Module responds: ACCEL IRRECV
  ```

So, the main board knows the inserted module has an accelerometer and a IR receiver. This is a very high level response and Matl Main Board doesn't care about what board is used.

Malt Board can send and receive commands based on specific protocols to accelerometer (for example).

This protocol is designed to be plug-and-play.

References in [useful links](https://github.com/maltboard/malt_main_board/wiki/Useful-Links).