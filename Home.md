# How to use extension with Hifive1.

## 1. Install Arduino IDE
   -Prepare for connecting Hifive1 to PC<br>
   Set the udev rules to allow the device to be accessed by the plugdev group:<br>
   
    >sudo vi /etc/udev/rules.d/99-openocd.rules

   Add the following lines and save the file (if they are not already there):<br>

    # These are for the HiFive1 Board  
    SUBSYSTEM=="usb", ATTRS{idVendor}=="0403",ATTRS{idProduct}=="6010", MODE="664", GROUP="plugdev"
    SUBSYSTEM=="tty", ATTRS{idVendor}=="0403",ATTRS{idProduct}=="6010", MODE="664", GROUP="plugdev"
    # These are for the Olimex Debugger for use with E310 Arty Dev Kit
    SUBSYSTEM=="usb", ATTRS{idVendor}=="15ba",ATTRS{idProduct}=="002a", MODE="664", GROUP="plugdev"
    SUBSYSTEM=="tty", ATTRS{idVendor}=="15ba",ATTRS{idProduct}=="002a", MODE="664", GROUP="plugdev"

   -Install arduino IDE <br>
   https://www.arduino.cc/en/main/software<br>
   (recommended to use Linux)<br>
   
   -Install the Hifive1 board package
   Launch the Arduino IDE<br>
   Navigate to File → Preferences and add the SiFive additional Board Manager URL below<br>
   http://static.dev.sifive.com/bsp/arduino/package_sifive_index.json<br>
   ![arduino](https://user-images.githubusercontent.com/38863546/51826808-ed0b5280-230d-11e9-9512-a591809aae51.png)

   Add the SiFive development kit boards using the Board Manager:<br>
   Tools → Board → Board Manager.<br>

   Search for “SiFive” and click Install to download and install the package. Restart your Arduino IDE, then find the 
HiFive1 under Tools → Board.<br>
   Select SiFive OpenOCD as the Programmer from the Tools menu.<br>
   ![arduino2](https://user-images.githubusercontent.com/38863546/51826935-3f4c7380-230e-11e9-87b8-82102ffb530b.png)


## 2. Upload sketch(.ino)
   -Select /dev/ttyUSB1 under Tool → Port.<br>
   -Copy code below and paste to Arduino IDE<br>
   https://github.com/amane3/scratch-extension-demo/blob/master/led-control-hifive1.ino
 
   -Click Sketch → Upload Using Programmer to upload sketch to board.<br>
     
## 3. Install Scratch Extensions Browser Plugin
   -Download and install plugins below.<br>
   https://scratch.mit.edu/info/ext_download/
   
## 4. Try extension blocks for hifive1.
   -Access link below and try to use extension blocks.<br>
   https://scratchx.org/?url=https://amane3.github.io/scratch-extension-demo/src/extension_demo_hifive1.js
   If it doesn't move to extension page automatically, please click "Open Extension URL" and paste 

   `https://amane3.github.io/scratch-extension-demo/src/extension_demo_hifive1.js`

   -If it doesn't work, please try changing COM port ordering. **There are two USB serial ports**<br>
   Open the Device Manager by pressing the Windows Key + R. Type “devmgmt.msc” and press Enter.<br>
   Expand the Ports (COM & LPT) section.<br>
   ![com port](https://user-images.githubusercontent.com/38863546/51829380-6d808200-2313-11e9-939f-586a2371b979.png)

   Right-click the COM port and select Properties.<br>
   Click the Port Settings tab and click Advanced.<br>
   Change **lower Port number to higher port number** or **higher port number to lower port number**.  

   Then, please try again.
