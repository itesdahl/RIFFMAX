# RIFF MAX

![CRIFF 600](RIFF_MAX.jpg)

This is a 600x600 size DIY printer that can be built without spending a fortune. 

I encourage the use of second hand parts and will not provide any complete BOM (listing specific new components/brands). 

The build is not difficult if you have some experience with diy printers. That said, there is no assembly manual and you have to remix/design some parts to fit your own components. Refer to the CAD-model https://drive.google.com/file/d/1i1L92lUC5QpFXlcHqCc1KpFy3_plSoD0/view?usp=sharing and my build series on Youtube https://youtube.com/playlist?list=PLTL7fGSeKc7w&si=dqJtB-Dt1xbu2sPj to figure out how I built mine. The Voron assembly manual for Voron 2.4 might be of some help for assembling the z-gear mechanism. It's different but similar.
 
> [!NOTE]
>I consider this to be a prototype. My printer is working well and I have no plans of designing a mk2 (last famous words)

## Some key information about my RIFF MAX build:

- Build plate 600 x 600 (assembly with 4 pcs 300x300 heat beds) 
- 2020 and 2040 extrusions 
- Flying gantry
- SKR 1.4 turbo and SKR Pico controller boards (use whatever you have that have enough drivers and can run Klipper)
- Radxa Rock 3C SBC (or a Pi. SBC with 3-4 USB ports recommended)
- MGN 12H rails/carriage on X, Y and Z. 
- Cartesian (the belts are a bit too long for corexy) 
- 9mm belts on Y. 6mm belt on X
- Klipper firmware 
- Dual Y steppermotors
- 5:1 gear reduction on the z axis lead screws
- Dragonburner with Sherpa micro 
- 4 x 360W 24V power supplies 
- 1 x 3.8A 5V power supply 

![CAD model2](zgear.png)
Geared Z-axis

### Cutting extrusions for the frame
- 4x2040 880mm for X
- 4x2040 775mm for Y 
- 4x2040 650mm for Z 

### Cutting extrusions for the gantry
- 1x2040 775mm for the back extrusion 
- 2x2020 755mm for Y
- 1x2020 711mm for X (meassure this one before cutting)

### (Optional) Cutting extrusions for the heastbeds
-  4x2040 850mm for the bed (change qty to match your heat bed type/layout)  

>[!TIP]
>Check the frame for squareness and adjust/correct  as needed.
>Mount the 4 z-motor mounts with M5 10mm bolts. The motor mounts makes the frame more rigid. Check the frame again for squareness. Do not skip the braces or top corner brackets. (if you enclose the printer with panels, you can replace the top brackets with those external panels. )


![CAD model](RIFF_MAX.png)
