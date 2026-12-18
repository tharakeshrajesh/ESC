---
title: "Custom BLDC ESC"
author: "Tharakesh"
description: "A custom brushless DC motor electronic speed controller designed from scratch in KiCad, including the schematics, PCB layout, BOM, and fabrication files. Rated for 12v 20a DC."
created_at: "2026-06-29"
---
# June 6, 2026: Researching ESC design

I researched how to make an ESC from scratch by watching several videos and reading a website. Most of the resources were not very helpful, but I found one video that was useful and used it to better understand the project.

![ESC research](https://cdn.hackclub.com/019f14b1-f321-767d-84c7-b72cf94f2ef8/image.png)

**Total time spent: 0.6 hours**

# June 7, 2026: Symbol and footprint importing

I chose the parts I would be using and imported their symbols and footprints into KiCad. It took longer than expected, but I finally finished and was ready to start working on the actual schematics.

![KiCad symbols and footprints](https://cdn.hackclub.com/019f14b2-52c4-7776-929f-21e5542beb40/image.png)

**Total time spent: 1 hour**

# June 9, 2026: Started schematics and did parts research

I did more research on the parts and added them to the BOM. I also started working on the schematics. The project was already turning out to be more complex than I originally expected.

![Parts research and schematics](https://cdn.hackclub.com/019f14b3-0d06-7ee5-b3f6-b9c8d2fc41b6/image.png)

**Total time spent: 1.5 hours**

# June 9, 2026: Trial and error

I spent more time researching parts and ran into the frustrating problem of changing footprints and components only to discover that a part would not work. I made only a little progress, but I learned to be more careful when selecting parts and footprints. I also added another item to the BOM.

![Part research](https://cdn.hackclub.com/019f14b3-9381-7767-8b86-43bfc1b9f85b/image.png)

**Total time spent: 2 hours**

# June 13, 2026: Painful schematics work

I added labels and cleaned up the schematic. I also spent about 30 minutes troubleshooting an issue with the N-channel MOSFETs after switching them to the correct symbol. I added SWD debugging, replaced the pads with an XT60 connector, and added the Schottky diode and inductor to the buck converter before wiring its pins.

![Schematic work](https://cdn.hackclub.com/019f14b4-38c6-7a8a-96bf-8d70742f9ea2/image.png)

**Total time spent: 3 hours**

# June 15, 2026: Wiring gate driver and MOSFETs

I mainly worked on the gate driver and MOSFETs. I had to replace the gate-driver symbol because the first one was incorrect even though I had checked that I was downloading the right one. I also realized I should have used net labels instead of global labels, but decided it was too late to change everything.

![Gate driver and MOSFET schematic](https://cdn.hackclub.com/019f14b4-65fb-73c6-86f8-a71c7fc4b220/image.png)

**Total time spent: 2.3 hours**

# June 15, 2026: Finishing schematics

I finished the remaining parts of the schematics. I used STM32CubeMX to determine which MCU ports I needed and used the datasheets to connect the remaining pins. Some of the datasheets were more confusing than expected, so by the end I was mostly hoping everything would work.

![Finished schematic work](https://cdn.hackclub.com/019f14b4-e1a7-7105-8369-0d37a442ab8d/image.png)

**Total time spent: 2.3 hours**

# June 16, 2026: Completed schematics and assigned footprints

I finally finished the schematics and caught a few mistakes, including an issue with the Schottky diode. I also almost forgot to add BEMF, which turned out to be fairly straightforward: I added a voltage divider for each phase. The most tedious part was finding the correct capacitors and resistors and checking datasheets to determine the right footprints.

![Completed schematics and footprints](https://cdn.hackclub.com/019f14b5-2698-7bc6-9d82-5761393cb210/image.png)

![Component selection](https://cdn.hackclub.com/019f14b5-551c-7a73-8e94-9f4962232183/image.png)

**Total time spent: 2.8 hours**

# June 19, 2026: Looking at schematics

I reviewed the schematics for mistakes and noticed that the buck converter was missing a decoupling capacitor. I searched DigiKey for an inexpensive option and also tried to reduce costs by finding cheaper bulk capacitors for decoupling the 12V input from the battery.

![Schematic review](https://cdn.hackclub.com/019f14b5-9174-7546-8c51-1b509ba7e6b1/image.png)

**Total time spent: 0.7 hours**

# June 20, 2026: Started PCB design

I started designing the PCB and quickly learned that it would take longer than expected. During the layout I realized that the STM32 needed capacitors on the VDD, VBAT, VREF, and VDDA pins. I also removed the 100uF buck-converter decoupling capacitor because the 12V input was coming directly from the two 470uF capacitors.

![Initial PCB design](https://cdn.hackclub.com/019f14b6-1dc3-75de-82a5-45459a98faa1/image.png)

![PCB design progress](https://cdn.hackclub.com/019f14b6-3720-75bc-9585-1a534c94aa95/image.png)

**Total time spent: 3.3 hours**

# June 21, 2026: Restarted PCB design

I realized about two hours into the layout that my traces were not wide enough to handle the current. The 12V traces needed to be much wider, around 4mm, while the 3.3V traces could be around 0.5mm. I restarted the routing by deleting the traces and vias so I could move some components to the other layer. I decided to finish that work later.

![PCB before restarting the layout](https://cdn.hackclub.com/019f14b7-ccaa-700c-87b1-e6ae4debaf13/image.png)

![Restarted PCB layout](https://cdn.hackclub.com/019f14b7-f041-7beb-9406-7eecf70c6d12/image.png)

**Total time spent: 3 hours**

# June 22, 2026: PCB design

I got a large amount of the PCB layout done and finished pretty much all of the front layer. I ran into some spacing issues, fixed them, and planned to work on the back layer and wiring next.

![Front layer](https://cdn.hackclub.com/019f14b8-ff9c-7aef-af98-694a9704c04c/image.png)

![Back layer](https://cdn.hackclub.com/019f14b9-16db-74f9-8580-2075fbb027f0/image.png)

![Both PCB layers](https://cdn.hackclub.com/019f14b9-3379-75da-8730-67d742a67e25/image.png)

**Total time spent: 2.5 hours**

# June 23, 2026: Back layer PCB design

I figured out a layout for the capacitors on the back without having to change too much on the front. Connecting the gate driver and MCU was much more difficult and required repeatedly editing both layers for only a few connections. The DRV8323's capacitors and shield made routing especially difficult because I could not place vias inside it like I could around the STM32. I continued with the two-layer PCB even though a four-layer board would have made the layout easier.

![Back layer](https://cdn.hackclub.com/019f14b9-d285-7e04-a092-b27ac994f4b4/image.png)

![Front layer](https://cdn.hackclub.com/019f14b9-fa68-75ef-8d32-47c3a97d74f4/image.png)

![Both layers](https://cdn.hackclub.com/019f14ba-082a-7e53-b283-73ccc6581ab4/image.png)

**Total time spent: 1.8 hours**

# June 29, 2026: Wiring gate driver

I wired the gate driver and added some of the required resistors. I was mainly focused on getting the gate-driver section connected correctly and hoped the layout would not introduce too much inductance.

![Gate driver wiring](https://cdn.hackclub.com/019f1527-ecc7-77bb-abdf-1587148f9fb9/image.png)

**Total time spent: 1.7 hours**

# June 30, 2026: Finished most of the gate driver connections

I managed to route most of the gate-driver connections, leaving only some smaller ratsnest connections. I also added a ground pour/copper fill. Some of the remaining connections were extremely difficult to route.

![Gate driver PCB routing](https://cdn.hackclub.com/019f1af9-685a-791d-a256-0645fc94db11/image.png)

**Total time spent: 3 hours**

# July 2, 2026: Finishing last few traces

I finished routing all of the previously unrouted traces. Some connections were particularly annoying to move, but I eventually worked them out. At this point I mainly needed to fix the remaining DRC errors.

![Completed PCB routing](https://cdn.hackclub.com/019f2549-0497-7782-8e50-3928b11f500a/image.png)

**Total time spent: 3 hours**

# July 3, 2026: Customizing silkscreen and adding 3D models

I checked and fixed some of the PCB warnings, then worked on the silkscreen. The silkscreen was not perfect because functionality was more important at this point. I also finished adding 3D models for components that were missing them.

![PCB silkscreen](https://cdn.hackclub.com/019f2b14-a2fa-7ae0-b388-0efcd4040250/image.png)

![PCB 3D models](https://cdn.hackclub.com/019f2b14-55f5-718e-8f64-c8f770cf7ac0/image.png)

**Total time spent: 1 hour**

# July 4, 2026: Getting components and reorganizing schematics

I started by putting the components into a cart and saving money where possible by ordering more components with the same specifications. For example, instead of buying both 6.3V 1uF and 25V 1uF capacitors, I could use the 25V version for both. This meant I also had to replace some footprints. I then reorganized the schematics.

Afterward, I found that some components were backordered, so I repeated the process on Mouser and replaced the unavailable parts. I finally finished the component selection.

![Component cart and schematic organization](https://cdn.hackclub.com/019f2f37-9f7d-771a-9840-8d2f64b17113/image.png)

![Updated schematic](https://cdn.hackclub.com/019f2f36-a3a4-7cf8-bce3-1e723a7d67a1/image.png)

![Final component selection](https://cdn.hackclub.com/019f2f37-f053-7821-9ed7-a41116f54692/image.png)

**Total time spent: 2.5 hours**

# July 6, 2026: Finishing touches and setting up GitHub repo

I made some final PCB layout changes, including moving components to improve their placement and rearranging silkscreen text. I also created the GitHub repository for the project.

![Final PCB layout and GitHub setup](https://cdn.hackclub.com/019f3870-b159-7240-8174-d84e569c48cc/image.png)

**Total time spent: 0.5 hours**

# July 6, 2026: Making fabrication files and organizing repo

I finished organizing the repository with additional folders and added the fabrication files. I also made more edits to the README and placed the PCB order through JLCPCB. I originally considered using 2oz copper, but the higher cost was too much, so I went with 1oz copper instead. I also added flux to the Mouser cart because I did not have any.

![Fabrication files and repository](https://cdn.hackclub.com/019f398d-6890-7fd0-be6d-c6e4bc25cda9/image.png)

![JLCPCB/Mouser cart](https://cdn.hackclub.com/019f398d-418f-72a2-ad90-8b1097e1a1f5/image.png)

![Additional cart screenshot](https://cdn.hackclub.com/019f3994-d513-7371-b95a-0743f8d859aa/image.png)

The total cost shown in the journal was around $61.

**Total time spent: 1.5 hours**

# July 22, 2026: Made requested changes

I made the requested changes by adding the LCSC parts even though I was not planning to use JLCPCB's assembly service. I also added more information to the README and added the STM32CubeMX files to the repository, since I had forgotten to include them earlier.

![Updated project files](https://cdn.hackclub.com/019f8c5e-6693-7e68-8c8c-1dcc032af4db/image.png)

**Total time spent: 1 hour**

# August 7, 2026: Updating and adding phase outputs

I updated the BOM and added the BOM information to the README. I also decided to add copper plates connected to the phase outputs.

![Updated BOM and phase outputs](https://cdn.hackclub.com/019fdf45-5ce2-71d2-a365-81825900ae4f/image.png)

**Total time spent: 1 hour**

# August 8, 2026: Finishing phase outputs

I continued working on the unplated copper sections because I initially did not know how to create them in KiCad. Aside from that, I had the other parts of the PCB finished and believed the design was ready.

![Unplated copper sections](https://cdn.hackclub.com/019fdf45-5ce2-71d2-a365-81825900ae4f/image.png)

**Total time spent: 1 hour**

# August 9, 2026: Finished adding the solder pads

I finished adding the solder pads using test points. The longest part was remembering how to generate the Gerber and other fabrication files. I then pushed the project to GitHub. The most annoying part was having to re-upload the images.

![Finished solder pads](https://cdn.hackclub.com/019fe976-3bef-7700-91c8-8ac87ca82917/image.png)

![Final PCB pads](https://cdn.hackclub.com/019fe976-6963-7496-9b9f-9a4c60d11f43/image.png)

**Total time spent: 0.5 hours**

# November 30, 2026: Received the PCB

After waiting for so long, I have finally received the PCB. It was assembled fully except for the XT60 connector. This is because while I was ordering the PCB assembly, PCBWay told me that they don't have the part so now I need to order that. Also need to order a ST-Link V2. I also do not have a BLDC motor or a 12v power supply but I should be able to borrow one from robotics. One of the mentors there was actually interested in my little project. It is also WAY smaller than I expected.

![PCB Front](https://cdn.hackclub.com/01a285a4-e75d-7d7d-9767-2da447290b7f/img_5412.jpg)
![PCB Back](https://cdn.hackclub.com/01a285a4-e96f-73c1-bccb-c6a81d7103fa/img_5411.jpg)

**Total time spent: No time recorded**

# December 13, 2026: Ordered ST-Link V2

I ordered the ST-Link V2 today but forgot the XT60 connector so now I have to pay extra if I want to buy that too now because of shipping. Let's gooooooo! A 60 cent part now costs $5! Yayy!!!!

**Total time spent: No time recorded**

# December 18, 2026: I just realized my mistake

So when I placed the assembly order on PCBWay, they told me that I had they had a part that didn't fit which was the XT60 connector and they sent me a picture (shown below). And I was curious why so I went back to my BOM and looked up the LCSC part number I put in and realized I put in C98733 which was an XT60-M. What I actually needed was the XT60PW-M which was C98732. That simple mistake cost me five more dollars. Well I fixed it now so no one else has to do that.

![PCBWay response UTC+8 9:00-18:00,Mon-Fri. Sat.9:00-12a.m.](https://cdn.hackclub.com/01a28b27-7730-74e2-8d17-02dda42d7ce9/image.png)

**Total time spent: No time recorded**
