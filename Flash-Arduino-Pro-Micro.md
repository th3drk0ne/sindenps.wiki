Note of warning on Arduino Pro Micro controllers, there is varying levels of quality out there so if it fails to program and you get an error like this
<img width="301" height="137" alt="image" src="https://github.com/user-attachments/assets/97ea77f1-4204-4877-bfd5-87cc74bc1318" />
this means the controller you are trying to program is unfortunately not compatible with the precompiled hex file. this GunCon2 file uses a sepcific implementation of the LUFA library which expects certain pull up resistors to be consistent


```powershell
.\prog.ps1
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

`