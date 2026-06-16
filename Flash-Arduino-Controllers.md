# GunCon2 Firmware - Arduino Pro Micro  #
****Note of warning on Arduino Pro Micro controllers****

****There are varying levels of quality out there so if it fails to program and you get an error like this****

<img width="368" height="149" alt="image" src="https://github.com/user-attachments/assets/173853db-4897-4fe8-8473-f393ac830454" />

This unfortunately means the controller you are trying to program is not compatible with the precompiled hex file. 
This GunCon2 hex file uses a specific implementation of the LUFA library which expects certain pull up resistors to be consistent.

****Firmware only works with the Micro USB version do not buy the USB C version as that 100% will not work with the usb error above****

**Known Working Controllers**

[SparkFun Pro Micro](https://www.digikey.com/en/products/detail/sparkfun-electronics/12640/5140825?so=99554280&content=productdetail_row&mkt_tok=MDI4LVNYSy01MDcAAAGiJQeX2E8e_QundUyVBNd5qu8QvW4mNaFlQiE7HI4hwo2Pl6HeLPhBgcrzeE7BlJPgEg5hGRn2M1dB_waM9iBXesJdnT9TxPJuXaNs3ciMqYg)

[AliExpress Clone](https://www.aliexpress.com/item/1005006742987619.html?spm=a2g0o.order_list.order_list_main.4.252f18022VToUW)

(Caveat on Clones, as they are cheap controllers you can still expect some DOA/Incompatible controllers, buy multiples)

***
Download the zip file here that contains the programming script [guncon2-flash](https://github.com/th3drk0ne/sindenps/raw/refs/heads/main/Firmware/PS2/guncon2-flash.zip)

Extract the contents to a folder on your computer for this guide i will be using c:\guncon2-flash but the location is not important

Open PowerShell as administrator and browse to the folder you extracted the zip file to

The files from this zip file will be blocked on your computer by default so run this command in the folder you extracted the files to unblock the files
```powershell
GCI -Recurse | Unblock-File
```

<img width="280" height="41" alt="image" src="https://github.com/user-attachments/assets/3550d66b-6fe1-4b01-a74b-7170ba05daa6" />

if you get an error running the script like below this is normal and just requires you to change the execution policy in your laptop 
<img width="933" height="101" alt="image" src="https://github.com/user-attachments/assets/b10dd737-bbd6-4ded-92a5-dee84735ed45" />

This is done easily by running the following command

```powershell
Set-Executionpolicy unrestricted
```
```powershell
.\prog.ps1
```
```powershell
Using port: COM9
Using bootloader port: COM10

avrdude: Version 7.2
         Copyright the AVRDUDE authors;
         see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

         System wide configuration file is C:\guncon2-flash\avrdude.conf

         Using Port                    : COM10
         Using Programmer              : avr109
         Overriding Baud Rate          : 57600
         AVR Part                      : ATmega32U4
         Chip Erase delay              : 9000 us
         PAGEL                         : PD7
         BS2                           : PA0
         RESET disposition             : possible i/o
         RETRY pulse                   : SCK
         Serial program mode           : yes
         Parallel program mode         : yes
         Timeout                       : 200
         StabDelay                     : 100
         CmdexeDelay                   : 25
         SyncLoops                     : 32
         PollIndex                     : 3
         PollValue                     : 0x53
         Memory Detail                 :

                                           Block Poll               Page                       Polled
           Memory Type Alias    Mode Delay Size  Indx Paged  Size   Size #Pages MinW  MaxW   ReadBack
           ----------- -------- ---- ----- ----- ---- ------ ------ ---- ------ ----- ----- ---------
           eeprom                 65    20     4    0 no       1024    4      0  9000  9000 0x00 0x00
           flash                  65     6   128    0 yes     32768  128    256  4500  4500 0x00 0x00
           lfuse                   0     0     0    0 no          1    1      0  9000  9000 0x00 0x00
           hfuse                   0     0     0    0 no          1    1      0  9000  9000 0x00 0x00
           efuse                   0     0     0    0 no          1    1      0  9000  9000 0x00 0x00
           lock                    0     0     0    0 no          1    1      0  9000  9000 0x00 0x00
           signature               0     0     0    0 no          3    1      0     0     0 0x00 0x00
           calibration             0     0     0    0 no          1    1      0     0     0 0x00 0x00

         Programmer Type : butterfly
         Description     : Atmel for bootloader using AppNote AVR109
connecting to programmer: .
Programmer id    = CATERIN; type = S
Software version = 1.0; no hardware version given
programmer supports auto addr increment
programmer supports buffered memory access with buffersize=128 bytes
avrdude: devcode selected: 0x44
avrdude: AVR device initialized and ready to accept instructions
avrdude: device signature = 0x1e9587 (probably m32u4)

avrdude: processing -U flash:w:guncon2.hex:i
avrdude: reading input file guncon2.hex for flash
         with 3688 bytes in 1 section within [0, 0xe67]
         using 29 pages and 24 pad bytes
avrdude: writing 3688 bytes flash ...
Writing | ################################################## | 100% 0.27 s
avrdude: 3688 bytes of flash written
avrdude: verifying flash memory against guncon2.hex
Reading | ################################################## | 100% 0.03 s
avrdude: 3688 bytes of flash verified

avrdude done.  Thank you.

Upload successful
Device detected: GunCon2
```


# G-Con45 Firmware - Arduino NANO V3.0 SuperMini #

### From Arduino IDE

Verify which port the Nano SuprerMini is presenting to on your system, most will show up as a CH340 serial device

Open the Arduino IDE and open the correct sketch for your region, this sketch can be found inthe driver package downloadable from the sinden site.
set the port discovered earlier and change the bootloader to the 

<img width="281" height="47" alt="image" src="https://github.com/user-attachments/assets/9fa1b011-4d53-47b1-89fd-4b27b1d62a9a" />`

Set the processor to old bootloader and set the com port discovered earlier
<img width="342" height="398" alt="image" src="https://github.com/user-attachments/assets/4f3b69c5-ff64-4f2e-a978-61777af8c46d" />`

<img width="428" height="83" alt="image" src="https://github.com/user-attachments/assets/accf5007-813b-4853-ace4-7327a3a7a076" />`

Press the Upload button on the top left of the ide to upload the sketch to the controller

### From SindenPS directly
Alternatively the SindenPS G-Con45 Adapter can be falshed directly form the Raspberry Pi\
(This currently only works for Arduino Nano controllers using the old bootloader)

[Flash G-Con45 Firmware](https://github.com/th3drk0ne/sindenps/wiki/User-Guide#12-flash-g-con45-firmware)





