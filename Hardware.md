The BattMan Pi hardware is similar to the original BattMan II hardware, with the following differences:
* Z1 CD4040 is replaced with 74HCT4040
* Z2 CD4050 is replaced with 74HCT125
* R38 and R42 pull up to 3.3V instead of 5V
* K1 and K2 are replaced with TX2-5V DPDT relays
* There is a jumper to connect a 5V supply from the GPIO header
* There is a 2.1mm barrel socket on the PCB for the charging PSU

The reasons for these changes are as follows. First, the BattMan Pi PCB is intended to connect to the Raspberry Pi GPIO header. The BattMan Pi circuit runs with 5V logic, but the Raspberry Pi runs with 3.3V logic. 74HCT parts are used as they will accept 3.3V or 5V as a logic 'high' signal. This means that the circuit could be used with another controller with 5V or 3.3V logic levels.  Unfortunately there is no pin-compatible 74HCT version of the CD4050 hex buffer, so a 74HCT125 quad buffer is specified.  This addresses the 3.3V outputs from the Pi controlling the BattMan circuit.

There are also two outputs from the BattMan circuit, which must operate at 3.3V levels to avoid damaging the Pi. Because the LM393 comparators have open-collector outputs this is achieved by pulling up to 3.3V instead of 5V.

For ease of construction and parts ordering the original SPDT and DPDT relays are replaced with two DPDT relays. In the circuit one of the poles of one relay is not used. The TX2-5V relay is physically small, with a contact rating of 2A @ 30V.

The 5V jumper is optional, and can be used for one of the following purposes:
* If the 5V regulator components on the PCB are not fitted, the jumper can be used to provide a 5V supply from the Raspberry Pi GPIO to the BattMan circuit.
* If the 5V regulator is fitted, the jumper can be used to provide a 5V supply to the Raspberry Pi via the GPIO header. It is anticipated that this will have sufficient current for a Pi Zero, but it has not been tested.

Finally, the 2.1mm barrel connector is a popular size for laptop PSUs, so a surplus or off-the-shelf power supply can be plugged in to the PCB directly.  Laptop PSUs are typically rated at 19V and around 2A, so should be suitable for this project.

At the time of writing (February 2017) the hardware and software have not been finished or tested, so some aspects of the project may change.