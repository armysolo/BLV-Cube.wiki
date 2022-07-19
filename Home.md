# Introduction

This wiki is currently a work in progress and goes through the steps to assemble the **standard** FYSETC BLV MGN Cube kit with the metal kit upgrade. This means the guide will focus on the standard build which includes:

* Dual independent Z leveling
* Duet 2 wifi(clone)
* BLTouch(clone)
* RepRap Firmware(current version 3.4.0) is preferred but Klipper is also supported. (I will not be covering Marlin or any other flavors)
* Metal kit upgrade replacing printed parts

The goal is to have a guide that will cover assembly of the standard kit. I will create additional guides detailing upgrading.

* Duet 3(clone)
* Raspberry Pi 4 to act as a SBC for the Duet 3
* Extruder(Orbiter or NF Crazy)
* Duet Tool Board
* Cable chain

I want to make it clear that any modifications I do will be limited. Any modifications covered will be approved by Ben as an authorized alternative to the original build. I already have a highly modified cube with triple independent Z, MIC6 bed, Mosquito liquid cooled hot end, Duet 3 and Duet Tool board. I had custom aluminum mounts made and used the Matched Height Kinematic kit from Mandela Rose Works. These guides will not cover anything like that. It will only cover mods that will be easily made available.

There is an option to purchase the kit with triple Z. They decided to offer the kit with the hardware needed for Triple Z because many people asked for it. If you decide to go with a triple Z setup understand resources are limited. You will need to use someone else setup or design something yourself. There is no official build for Triple Z at this time.

A triple Z addon has been discussed and is currently in development. We are also in the process of designing the Metal Kit V2 but at this time I have no further updates.

# Build Links
1. [Frame Assembly](https://github.com/armysolo/BLV-Cube/wiki/1.-Frame-Assembly)

# Resources

BLV [Facebook](https://www.facebook.com/groups/BenLevi) page

We’re on [Discord](https://discord.gg/zY4GBfuzC4)!

The FYSETC kit can be purchased [here](https://s.click.aliexpress.com/e/_ACzKw1).

[BLV Projects](https://www.blvprojects.com/) page contains all of Ben’s completed kits.

A gorgeous [alternative](https://www.blvprojects.com/post/new-front-panel-beta) to the original boring front panel.

[FYSETC Github](https://github.com/FYSETC/FYSETC-BLV-MGN-CUBE) repository

My [Github](https://github.com/armysolo) where you can find configs, modified files and other goodies.

Duet [Forum](https://forum.duet3d.com/)-Tons of information on here

Duet3D [documentation](https://docs.duet3d.com/)-Bookmark this page. All the information you would need to setup and configure the firmware can be found here. I have spent hundreds of hours reading through this site

Configuring [input shaping](https://docs.duet3d.com/en/User_manual/Tuning/Input_shaping_plugin) with RRF 3.4.0

How do I [crimp](https://www.youtube.com/watch?v=D1ErLvXlOTs) the connectors?

Tuning [Macros](https://forum.duet3d.com/topic/6181/tuning-macros-menus-accel-jerk-retraction-pressure-advance)

You can download the original printed parts step file [here](https://github.com/armysolo/BLV-Cube/tree/main/OEM%20Printed%20Parts). Although it's recommended to use the metal parts upgrade. Yes it will cost you more but the results are exponentially better.

# Klipper
[Klipper](https://www.klipper3d.org/) Documentation

When finished be sure to go through the [Configuration Checks](https://www.klipper3d.org/Config_checks.html)

[Adding an accelerometer](https://www.klipper3d.org/Measuring_Resonances.html)

# FYSETC Instructions
[Frame Assembly](https://www.youtube.com/watch?v=OTl3H-6wCEU)

[Step 1](https://www.youtube.com/watch?v=-2VnD1bWH-g)

[Step 2](https://www.youtube.com/watch?v=fzRfXD17uyA)

[Step 3](https://www.youtube.com/watch?v=oZXPe5NAmO8)

[Step 4](https://www.youtube.com/watch?v=ZxM9j8p_UtI)

[Step 5](https://www.youtube.com/watch?v=OYkw1OxLap4)

[Step 6](https://www.youtube.com/watch?v=LPNwPUBQ0m0)

[Step 7](https://www.youtube.com/watch?v=KnPkUY0QOnw)

# Printed Parts List
These are the parts you will need to print for the standard build. All files can be found in the original download package unless noted.

## Required:

### Frame Jigs
* 2x 2040_Jig.stl
* 2x 2020_Jig.stl

### X Carriage
* 1x [X Carriage Wire Tube Holder.stl](https://github.com/armysolo/BLV-Cube/blob/main/FYSETC%20Modified%20Printed%20Parts/X%20Carriage%20Wire%20Tube%20Holder.STL)
* 1x X carriage shield for the metal kit.stl
* 1x Metal kit - BLtouch adapter.stl - For rear mounted BLTouch
* 1x [BLTouch Front Mount Adapter.st](https://github.com/armysolo/BLV-Cube/blob/main/FYSETC%20Modified%20Printed%20Parts/BLTouch%20Front%20Mount%20Adapter.STL)l - For front mounted BLTouch
* 1x [Bearing tool](https://www.facebook.com/groups/BenLevi/permalink/832457864148418)

### Bed
* 1x Bed_frame_cover_-_front_left.stl
* 1x Bed_frame_cover_-_front_right.stl
* 1x Bed_frame_cover_-_Rear_left.stl
* 1x Bed_frame_cover_-_Rear_right.stl
* 4x [Bed Spacer.stl](https://github.com/armysolo/BLV-Cube/blob/main/FYSETC%20Modified%20Printed%20Parts/Bed%20Spacer.STL)

### Front Panel
* 1x Left Panel Face.stl
* 1x Left Small Panel.stl
* 1x Right Panel.stl
* 1x Right Small Panel.stl
* 1x Left Circle.stl
* 3x L Inner Fan.stl
* 3x L tip.stl
* 1x Right Circle.stl
* 1x Middle Circle.stl
* 1x Left Grill.stl
* 1x Left Lower Grill.stl
* 1x Right Grill.stl
* 1x Right Lower Grill.stl
* 1x Left Net.stl
* 1x Right Net.stl
* 1x Middle BLV Name Plate.stl
* 1x Letters
** To make it easier print 3x L tips and 3x L Inner Fan instead of each individual L/M/R Tips and inner fans

### Stepper fan mounts
* 1x Right_motor_40mm_fan_mount.stl
* 1x Left_motor_40mm_fan_mount.stl

### LED Diffusers
* 1x Leds_diffuser_-_front_left.stl
* 1x Leds_diffuser_-_front_right.stl
* 1x Leds_diffuser_-_rear_left.stl
* 1x Leds_diffuser_-_rear_right.stl

### Feet
* 2x [LF RR Foot.stl](https://github.com/armysolo/BLV-Cube/blob/main/FYSETC%20Modified%20Printed%20Parts/LF%20RR%20Foot.STL)
* 2x [LR RF Foot.stl](https://github.com/armysolo/BLV-Cube/blob/main/FYSETC%20Modified%20Printed%20Parts/LR%20RF%20Foot.STL)

### Y Endstop - Not applicable to new metal kits from FYSETC
* 1x Y_Endstop_-_Front_Left_-_Rear_left.stl

## Optional

### Air Scrubber
* 2x Air_scrubber_-_back_cap.stl
* 2x Air_scrubber_-_main_box.stl
* 2x Air_scrubber_-_screw_spacer_1.stl
* 2x Air_scrubber_-_screw_spacer_2.stl

### Brass Brush
* 1x [Brass Brush Base.stl](https://github.com/armysolo/BLV-Cube/blob/main/FYSETC%20Modified%20Printed%20Parts/Brass%20Brush%20Base.STL)
* 1x Nozzle_cleaner_-_main_holder.stl
* 2x Nozzle_cleaner_-_spacer X2.stl

### Grill
* 2x bottom_grill X2.stl
* 4x Grill X4.stl

### ADXL345 Mount-Klipper only
* 1x [ADXL345 X Carriage Rear Plate Mount.STL](https://github.com/armysolo/BLV-Cube/tree/main/BLV%20MGN%20Cube%20Metal%20Kit%20Parts/Metal%20Kit%20ADXL345%20Rear%20Plate%20Mount)

### Duet Tool Board Mount-RRF Only
* 1x [Duet Toolboard v1.1 Metal Carriage Rear Mount.STL](https://github.com/armysolo/BLV-Cube/blob/main/BLV%20MGN%20Cube%20Metal%20Kit%20Parts/Metal%20Kit%20Duet%20Tool%20Board%20Mount/Duet%20Toolboard%20v1.1%20Metal%20Carriage%20Rear%20Mount.STL)

# Additional Information
I wasn’t paid to write these guides. Ben asked me to do it as a favor to him. Considering all that he’s done for our community I felt it was the least I co# uld do. To be honest even though it took about 2 months to build and document, I had a lot of fun doing it. It forced me to write guides in a manner that was easy for everyone to understand and cleanup my [Github](https://github.com/armysolo) so I could share any files that were used that aren’t part of the original download. You’re not obligated but if you would like, feel free to [donate](https://www.paypal.com/paypalme/DHusoloBLV).

[BLV MGN Cube Troubleshooting](https://www.ifixit.com/Wiki/BLV_MGN_Cube_Troubleshooting)



































































































