The system consists of 3 basic sizes of modules, 100mm, 150mm and 200mm. For the 100mm and the 150mm frame there is a backpanel bus that interconnects the modules together for power delivery. The 200mm frame uses two of the 100mm PCBs.

There are lots of parts, but it's rather simple.

You start with your power supply (called the Feeder). This goes furthest left and you add modules to right. The power supply module will usually contain your step down (or up) converters. 

A module consists of, A frame, front panel, top panel and a lid. Each module allows for customization. So your can put your variable power supply on the top panel and a usb charger in the front panel. 

The back panel bus is equipped to transfer 24 V, 12 V and 5 V (and GND, duh), which we feed into the system by one of the "Supply" modules. At the moment i made an SFX-PSU supply module (supplying 12 V and 5 V) and one with a 5.5mm barrel jack and XT60 jack (Using 24 V supplies and step-down converters for 12 V and 5 V). Both of these supply modules feature the PowerFeed PCB to feed into the backpanel bus. Because 24 V is rarely needed for most of the modules, the easiest and safest way to use this system is the SFX module, which just plugs into the PowerFeed PCB.

Obviously you can just run wires between the modules and omit the backpanel bus, but it will probably make me a little sad.

If you are using the bus, individual modules just plug into each other to form a single unit. 

With 2 little printed clips you can secure the modules together so they don't seperate during the occasional earthquake or lab-ragequit.🙄

Almost none of the 3d printable pieces require supports. The frame of each module has integrated supports at one position, that you will need to cut away after printing:
