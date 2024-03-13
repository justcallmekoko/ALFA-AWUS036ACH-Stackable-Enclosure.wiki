# Assembly

## Components
The following components are required to build **one** full unit. If you are building the standard enclosure, do not pay attention to the "Active Cooling" components.

### Common
- 1x [ALFA AWUS036ACH WiFi Adapter](https://www.amazon.com/gp/product/B08SJC78FH/ref=ppx_yo_dt_b_asin_title_o04_s01?ie=UTF8&psc=1)
- 1x [ALFA AWUS036ACH Cover](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/blob/develop/Mechanical/Print%20Files/STLs/ALFA%20AWUS036ACH%20Cover.stl)
- 4x [M2 x 6mm Thread Forming Screws](https://www.mcmaster.com/96817A844/)
- 1x 9mm x 9mm Heatsink

### Option 1 (Standard)
- 1x [ALFA AWUS036ACH Frame (Standard)](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/blob/develop/Mechanical/Print%20Files/STLs/ALFA%20AWUS036ACH%20Frame%20(Standard).stl)

### Option 2 (Active Cooling)
- 1x [ALFA AWUS036ACH Frame (Active Cooling)](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/blob/develop/Mechanical/Print%20Files/STLs/ALFA%20AWUS036ACH%20Frame%20(Active%20Cooling).stl)
- 1x [30mm x 7mm 5V 2-pin fan](https://www.amazon.com/gp/product/B07G97L9TL/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
- 4x [M2.5 x 14mm Screws](https://www.mcmaster.com/95836A213/) (**If your fan does not come with them**)
- 4x [M2.5 Nuts](https://www.mcmaster.com/94150A310/) (**If your fan does not come with them**)

## Assembly
The following instructions outline the process to build **one** full unit. If you are building the standard enclosure, do not pay attention to the "Active Cooling" components. Anything marked with "**(Active Cooling)**" can be skipped for standard build procedures. 

1. Print the 3D printable components required for your specific build
2. **(Active Cooling)** Install the 30mm fan in your ALFA AWUS036ACH Frame
    - Ensure the sticker side of the fan faces inside the frame
    - Make sure the wires coming out of the fan are in the top corner (open side of the frame)
    - Use your included/purchases M2.5 screws and nuts to mount the fan
3. Remove the ALFA AWUS036ACH from its stock enclosure
    - Remove the two rubber pads to reveal the two thread forming screws holding the enclosure together
    - **SAVE THESE SCREWS.** They will be used later
4. Place your 9mm x 9mm heatsink on the main MCU of the ALFA AWUS036ACH
    - It is suggested to use an alcohol wipe to remove any oils or debris from the surface of the MCU to ensure good adhesion
5. **(Active Cooling)** Solder the wires from the 30mm fan to the ALFA AWUS036ACH *Figure 1*, *Figure 2*
    - The voltage wire will solder to the anode(**+**) of the electrolytic capacitor *Figure 1*
    - The ground wire will solder to one of the large ground pads next to the USB-C port *Figure 1*
    - Ensure your final result looks like *Figure 2*
6. Install the ALFA AWUS036ACH in the enclosure
    - Place the ALFA AWUS036ACH face down in the frame
    - Place the cover over the back of the ALFA AWUS036ACH
    - Use the 4x M2 x 6mm thread forming screws to fasten the four corners of the cover
    - Use the two screws saved from the stock enclosure to fasten the two remaining holes of the cover
7. Call your Mom to tell her what you did. She'll be so proud of you

## Usage
The dovetail joints allow the individual enclosures to be stacked on one another. This will keep multiple cards consolidated and neat for large operations. See *Figure 5 - Figure 11*.

## Images
*Figure 1*  
![C46FEAAB-BD07-4781-9635-BFC7F2B607D2 - Copy](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/assets/25190487/a926e65c-97c2-4781-a8e5-5b24fe6b3d88)

*Figure 2*  
![BF776815-1416-400A-BFB2-CE3DDEC73C67 - Copy](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/assets/25190487/765dd9bf-d7ae-412f-a0d0-92c3ebe4ed17)

*Figure 3*  
![6FC2ADE8-DE38-4AF9-94E9-E141F46ADBF4 - Copy](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/assets/25190487/c90bd259-b152-429d-a583-13326d6e1ff6)

*Figure 4*  
![7C500CE8-EF02-4F1A-AC4B-BF7FE29D7DCD - Copy](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/assets/25190487/3db5b7db-4a7a-4194-9dc2-2fc78ea612ae)

*Figure 5*  
![398ACA81-F1D8-4AC5-8400-F8A11D84CCBA - Copy](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/assets/25190487/abd8031b-9955-4371-b496-37e664979ec1)

*Figure 6*  
![216288D5-1306-4672-9AF5-DCCDAFAD2633 - Copy](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/assets/25190487/fe1700e4-d435-477c-86e4-cb2916298a29)

*Figure 7*  
![0627800A-5571-4DE5-A1C4-C43F6E448397 - Copy](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/assets/25190487/45af8754-555c-453d-8248-33a05cae3ab5)

*Figure 8*  
![A1BE4BF0-B0A2-46F7-A993-A7287AD0E793 - Copy](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/assets/25190487/0164bb23-10d6-427c-9fdc-d03a4af64afc)

*Figure 9*  
![C2384BF7-6AEF-4B5E-9521-423D763A3900 - Copy](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/assets/25190487/98bf1d9c-dc4a-4211-8a52-30d6c74dc226)

*Figure 10*  
![EB774610-0D77-4C94-B84A-6DBB7A8B1FAC - Copy](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/assets/25190487/2439d1b6-bfb3-47ab-8ce3-4306025a3d2a)

*Figure 11*  
![EEFACD3D-7220-4D9C-A8AF-2BEFCF5E7589 - Copy](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/assets/25190487/f14801be-f4a1-4bec-9eb7-ceba8f78871a)

*Figure 12*  
![IMG_9090 - Copy](https://github.com/justcallmekoko/ALFA-AWUS036ACH-Stackable-Enclosure/assets/25190487/7fb26e20-5ed1-4f9e-af05-044be6b05d56)
