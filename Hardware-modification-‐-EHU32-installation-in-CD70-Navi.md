### Soldering the minimal necessary components to enable the Aux input in any CD70 Navi

Required tools: 
1. fine tweezers, 
2. fine-tip soldering iron,
3. solder,
4. something to clean the tip with. 
5. Solder wick can help as well, if you know how to use it.


Required components: 
1. Resistors - 2x 100k 0603, 2x 47k 0603; alternatively you can use 33k and 39k 0603 resistors;
2. Capacitors - 2x 220nF (or 470nF) through-hole film caps (ceramic 0805 or 0603 will work as well), 

Note that this requires some experience with SMD soldering, if you're not sure whether you're capable of doing this, you're better off having someone else do the soldering.

Disasseble the CD70 headunit. Remove the front panel (unscrew the copper side plates holding the front first), then remove both the Audio CD and Navi CD drives. Afterwards remove part of the steel cage holding on the front, it is held with tabs that you can bend out of the way. Carefully remove the large metal shielding from the mainboard (it's press fit) and focus on the top left corner underneath.

<img width="1249" height="976" alt="2025-08-15_04-03-24" src="https://github.com/user-attachments/assets/940e7b67-6976-429c-9733-e7bbeefcca83" />

Now you'll have to install the 4 resistors. If you have solder wick, wick the 8 pads clean of solder, then tin 4 pads on the right. Take the resistor with tweezers and slide it in place while heating up the pad on the right, repeat for the remaining 3 resistors. Add solder to the other pad, afterwards verify connections with a multimeter.
Install the previously removed shielding. 

<img width="1393" height="970" alt="2025-08-15_17-51-46" src="https://github.com/user-attachments/assets/e122452b-d673-4c9d-9179-dbee8b017aca" />

All that's left is adding the capacitors on the other side of the PCB. If you're using ceramic caps, just place them on the designated pads (between AUX_x_CAP and AUX_x, for both of the caps). The capacitor on the left is the left channel, while the one on the right is the right channel. Use the leftmost pads (_CAP) to route the input audio signal (ie. from PCM5102).

If you're using through-hole caps, it's better to solder them directly to the PCM5102 board and then use a flexible wire to connect the audio channels to the PCB - pads labeled with Aux_R and Aux_L - in order to avoid unnecessary strain (and possible damage) on the solder pads on CD70's PCB.
Audio ground can be soldered to any ground point on the PCB, such as the large square pad of the place where TDA8579 would be located.

### Bypassing TDA8579 to achieve the best possible dynamic range (for factory installed Aux)

In my experience, it is highly desirable to bypass the TDA8579 input amplifier to enjoy the best possible audio quality. This is fully reversible - all you need is two capacitors (through-hole 220nF or 470nF caps will be the easiest to install).

<img width="1561" height="982" alt="2025-08-15_04-44-33" src="https://github.com/user-attachments/assets/74aaab14-cbec-41c7-b5ec-a16601e91370" />

![IMG_20250811_142827659](https://github.com/user-attachments/assets/d1782478-ec68-46a0-9cf8-5d7bbef934b1)

Add a generous amount of solder to the two highlighted capacitors and "slide" them out of the place with your soldering iron while holding them with tweezers. Solder one side of the capacitor to some ground point so you don't lose the original caps.

![IMG_20250811_143614135](https://github.com/user-attachments/assets/8446ffed-ce5d-4310-b235-6ce5ef01e0b4)

As for soldering the audio input to the bypassed TDA8579 refer to the last steps of "[Soldering the minimal necessary components to enable the Aux input in any CD70 Navi](https://github.com/PNKP237/EHU32/wiki/Hardware-modification-%E2%80%90-EHU32-installation-in-CD70-Navi#soldering-the-minimal-necessary-components-to-enable-the-aux-input-in-any-cd70-navi)" (above this one).


---------------
### Enabling Aux input in any CD70 Navi

Required hardware: CD burner, blank CD-R, ESP32 with a CAN transceiver (alternatively OPCOM/Tech2).
Required software: ImgBurn, 2007 or 2008 Navi software image file.

Burn the CD-R using the *.ccd image file with ImgBurn. 

> [!WARNING]
> BURN AT THE LOWEST POSSIBLE SPEED SUPPORTED BY YOUR CD BURNER. Burning at higher speed than 10x will make it unreadable by the headunit, leading to a failed update which has a 100% chance to brick your CD70 unit.


Go to your car, turn on the radio and insert the update CD-R into the Navi drive, then go ahead with the update. 

> [!WARNING]
> Your vehicle will be immobilized for at least 10 minutes, otherwise you risk bricking your headunit - if the engine is running, don't turn it off; if the engine is not running, don't attempt to start it. 
After the update is complete you will have to either use OPCOM or my ESP32 sketch to program a different Code Index in order to enable the Aux input.


--------------
### Installing EHU32 in your CD70 unit

Required hardware: CD70Navi with Aux activated, ESP32 dev board, wi-fi antenna, MCP2551 module, PCM5102 DAC module, 8-12V to 5V step-down module (or a 5V linear regulator with some capacitors), some sufficiently-flexible wires, optionally two film capacitors (if you opted to bypass the ceramic caps)
Required tools: a soldering iron, solder wire (preferably leaded), wire cutters, tweezers

Flash your ESP32 board with the package from EHU32 Releases page. As for mounting the modules you've got several options:
- removing through-hole pins from the modules and soldering them together on a piece of cardboard/perfboard - this solution fits neatly between CD70's PCB and the chassis - note that removing pins shouldn't be attempted by novices in soldering (unless your modules come without soldered pins)
- installing the modules vertically in the space between the Navi CD drive and the walls of the chassis. Will probably result in wiring spaghetti and might be difficult to insulate, but should be easier for beginners.
- removing the Navi CD drive and using that space to fit EHU32 - this compromises on the headunit's functionality, but gives you a lot of space inside in case you don't care about the navigation part

![IMG_20250812_135402557](https://github.com/user-attachments/assets/37ccb7d8-5ab1-4061-a2cf-0cbb79a2e941)

I have removed the through-hole pins from all of my modules and stuck them down to a piece of cardboard, afterwards I cut the wires to length and soldered them down according to the PDF in this repo. If I were using a step-down 5V module to power my boards, I'd have probably put it right next to them, but I use a 7805 linear regulator with capacitors. 

![IMG_20250812_135413588](https://github.com/user-attachments/assets/0de08a53-e993-4b1a-bb7c-29c2d83a8669)
This is not exactly my finest work, but it stood the test of time. It's been integrated in my car's headunit since February of 2024.

![IMG_20250812_140101980](https://github.com/user-attachments/assets/c5b8bb24-eb03-4f2d-b9e4-51f822e5ded8)
I have soldered the tab of the regulator to one of the mounting points of the chassis in order to dissipate the heat efficiently and make sure that the module is well secured with a large blob of solder.

Steal the power from the large ceramic capacitor on the top side of the PCB.

![IMG_20250812_140433229](https://github.com/user-attachments/assets/f15bae79-87f1-4266-8eae-214371075b27)
This is about 8V which is used to power the CD drive, it is switched on whenever CD70 is powered on and turns off after some time after turning off the radio, as such you can be sure that it not going to drain your battery. 

<img width="528" height="593" alt="2025-08-15_03-29-52" src="https://github.com/user-attachments/assets/fc363e09-9d12-46a6-a43d-c62a5db395d9" />

Apart from power, you will have to use five additional wires - two for CAN-H and CAN-L (located on two pads next to the TDA1040 chip) and three for the audio output (audio left, audio right, ground). Note that you should use flexible wires to attach the CAN bus and audio output to the board, otherwise you risk ripping off the pads from the headunit's board and possibly damaging it beyond repair.
These two test points/vias give you a convenient access to the MS-CAN bus. The longer track is for CAN-H, the shorter one is for CAN-L.

<img width="1464" height="813" alt="2025-08-15_03-34-41" src="https://github.com/user-attachments/assets/ee2cff82-e799-4dcd-bb65-3904cc38919e" />

Now you have to route the audio input. This would be a good time to solder the two film capacitors to the PCM5102 board and then use wires to complete the connection to the headunit's circuit board, bypassing TDA8579 - refer to "Bypassing TDA8579 to achieve the best possible dynamic range (for factory installed Aux)" for details.
If you don't want to move the ceramic caps, you will either have to desolder the TDA8579 chip or cut the PCB traces between the capacitors and the TDA8579 chip.

<details>
<summary>Cutting the PCB traces from TDA8579 (bypassing factory Aux)</summary>
<img width="1126" height="686" alt="2025-09-18_02-35-22" src="https://github.com/user-attachments/assets/8858a5a5-88a9-45ae-b220-ebc431ac1e7d" />

Make sure to cut the traces as pictured with the red line. Verify with a multimeter!
</details>

If you want to leave the Aux input path intact you will have to solder the audio input to the main wire harness connector.


<details>
<summary>**How to install audio input with factory Aux**</summary>
<img width="676" height="622" alt="2025-08-15_01-41-28" src="https://github.com/user-attachments/assets/06450f98-790b-4618-a19e-2c215a378d35" />
</details>


Make sure you didn't create any shorts, be it on the headunit's PCB or any of the modules. Additionaly, check whether CAN-H and CAN-L are wired properly, otherwise none of the MS-CAN devices will work properly.

---------------------
### Routing the Bluetooth antenna outside the headunit

You need to make sure that the antenna is outside the headunit's steel cage in order to provide good signal level of the connected bluetooth device.

![IMG_20250812_142501612](https://github.com/user-attachments/assets/ff4ce44e-3f59-4a07-8cc0-5f4aec8e770b)

Route the antenna through the Navi CD slot and make sure it stays out of the CD's way. The antenna's coax wire can be forced through a slit on the CD70's front panel - that provides solid wireless connection, as long as the connected device is inside the vehicle.
![IMG_20250812_143236926](https://github.com/user-attachments/assets/3401baf1-f722-4b8d-9d07-be2c5e75b136)



