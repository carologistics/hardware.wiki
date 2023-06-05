This WiKi entry is written by @techtasie. I am not the person who set up the Gripper controller setup for Arduino, but I am the one who had to change some TMC2208 stepper drivers and got into a lot of trouble. To save everyone after me a lot of time, I am documenting here what I did to set up the new stepper drivers. Everything is working again, but I cannot be sure that every step I did was the right one or that I may not have missed one.

> :warning: **CAUSION**: The power has to be disconnected, i.e., the 24V main power, in order to touch anything Arduino-related. Otherwise, you risk destroying the stepper driver!


# Hardware configuration!
## Solder Pads
There are multiple ways to use the TMC2208 stepper driver. The one used here is not officially documented. Because you are bridging 2 contacts to flash the TMC2208, all online publications suggested connecting all 3 solder pads. But as the image shows, there are just 2 solder pads soldered together. I never tried using all 3 together as suggested online, but instead opted to follow the legacy setup. This setup is necessary to set the OTP bits in a later step.

![Solder Pads](https://github.com/carologistics/hardware/blob/master/TMC2208/Solder_Pads.jpg?raw=true)

## PDN_UART
The PDN_UART pin is used to communicate with the TMC2208 chip directly to read and write to registers. In order to program the registers, you need to connect the PDN_UART pin to a serial programmer (every RS232). But you can get from [Aliexpress](https://www.aliexpress.com/item/32867353539.html?algo_pvid=0af9f84c-fe23-4a87-9d44-b28a45a11acd&algo_exp_id=0af9f84c-fe23-4a87-9d44-b28a45a11acd-0&pdp_npi=3%40dis%21EUR%214.47%213.0%21%21%21%21%21%402100baf316858073761542017d0774%2165555236912%21sea%21DE%210&curPageLogUid=tcdzT6KzduH3) a tester and programmer set that already has the correct connection; otherwise, you need to connect it like the following image:

![Pinout](https://github.com/carologistics/hardware/blob/master/TMC2208/programmer_pinout.png?raw=true)

The tester from Aliexpress will provide the 5V in order to communicate with the TMC2208 itself. If there is no 5V power source available, you can do what has been done before, i.e., soldering the PDN_UART pin through the TMC2208 and connect a jumper wire to the serial programmer while powering it on the Arduino shield.

# Flashing the OTP_REGISTER
> :warning: **EXTREME CAUSION**: Any write to an OTP register is permanent. It can only be written to once and set to 1. Therefore, read this section in its entirety before doing anything!!!

A mirror of the Linux version is available in this repository. The ScriptCommunicator is a scripting framework made for the serial port. You also need the TMC2208 script for the ScriptCommunicator. This script is called [TMC220X.scez](https://github.com/watterott/SilentStepStick/raw/master/ScriptCommunicator/TMC220X.scez) a mirror is also available in this repo.

You need to extract the ScriptComunicator and launch it with the TMC220X.scez script:

```
./ScriptCommunicator TMC220X.scez
```

A UI will appear in which you can select the port of the serial adapter. After clicking connect, the current settings are loaded.
You can leave everything on default. Anything you change on the first and second tabs will be in RAM only. Meaning as soon as the TMC2208 loses its power, the settings will reset. You want to set 2 settings `en_SpreadCycle=1` and `TOFF=2`. If you look at the datasheet or just the text that is shown on the OTP tab in SerialCommunicator, you can see that you need to write to the registers `otp2.7` for the `en_SpreadCycle=1` and the `otp1.3` for the `TOFF=2`. You do that by selecting the number and then press the big button called "Write 1-Bit to OTP memory". Make sure that you selected the correct one. After writing those two bits, you should be done with this driver.

> :warning: **CAUSION**: Always make sure that the driver is working afterwards before going to the next one. Because if you are doing anything wrong with writing OTP, you can't reverse it!

# VREF
Last but not least, the `VREF` has to be set on all the TMC2208. This is done by measuring the voltage between the ground of the CNC-Shield and the potentiometer. It is best practice to connect the potentiometer to the screwdriver you are using to change the `VREF. There is a [formula](https://all3dp.com/2/vref-calculator-tmc2209-tmc2208-a4988/) to calculate the `VREF, but I have found that setting it to `0.5 V` initially and then increasing it until it moves well works best. I ended up with `0.8 V` for the X, Y, and Z motors, and `1.0 V` for the Gripper motor. (NOTE: The gripper motor is smaller than the others, so this may be subject to change.)

# Usefull Link collection
* https://learn.watterott.com/silentstepstick/configurator/
* https://youtu.be/7VHwcEroHPk
* https://youtu.be/FEgirEyEUbo
* https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC220x_TMC2224_datasheet_Rev1.09.pdf