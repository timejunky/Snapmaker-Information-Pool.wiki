******Please be aware that this is not an official guide! Therefore, it is your own risc to follow this guide!!! ******

Any donation are appreciated!
https://paypal.me/3dJunky?country.x=LU&locale.x=en_US


***
**Note**:
> If you go for Ray, then follow this link for an official guide
> 1. https://wiki.snapmaker.com/general/manual/use_ray_with_lightburn_guide?fbclid=IwAR3MMohOytgnV6zOvix4r5f9FWZhqKA86wKsu3vbpsU9sBRXwgp6j4JdN7o
> 2. https://www.youtube.com/watch?v=v3RDzOrlCTM&t=317s
***

Continues reading, if you use a SnapMaker 2.0!

# General Information

Install guide for the 40W module is here https://wiki.snapmaker.com/en/Snapmaker_2/manual/install_20w_40w_laser_on_350_models 


> There is a new LightBurn guide from SnapMaker itself. It is up to you which guide you want to follow.
https://wiki.snapmaker.com/en/general/manual/use_ray_with_lightburn_guide?



The following information are a collection, update and extension at my own (author: timeJunky) which I use for my machine. 

First of all, you have to distinguish between gCode and Macros. There is also a starting gCode **StartCode** and an ending gCode **EndCode**. Both must be set in the device settings after **defining a device**. 
Furthermore, macros can be defined to de-/activate and/or control with snippeds of gCode. Keep the difference in mind!

However, there are different ways to use the SnapMaker on Lightburn.

For the **device setup** you can use the Snapmaker 2.0. or the Marlin definition.
Both configuration requires an USB cable.

**Hint:**
> An ethernet to USB adapter can help to manage the distance. But it is highly risky to run the laser without being present.
> Especially, the air assist is increasing the probability of flames!

Initially, it is required to define an own device for each Laser Module as the starting value for the Z is different depending on your printer.
This Z value is defined in the **StartCode**

There are many guides in the internet.
e.g. use this guide for your z-value https://wiki.snapmaker.com/general/manual/adjust_laser_height_using_lightburn
In the end of the calibration you will have a z value on the left of your SnapMaker 2.0`s display and 0 on the right.

If you have done this steps already, and your module is somehow fixed in the high, you can directly read the z value by stepping down to 0 of the right z  value.

As a result, this guide is only a synopsis of my way!

![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/b4b21237-4c48-4023-a37b-b485dea5c34c)

![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/f24a452b-9a37-44dc-9088-007f29ba08ac)

Choose yourself, which one you want. The difference is currently the option "inline". Search for "inline laser SnapMaker LightBurn" for a good decision.


![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/be77bbf7-3b28-4af5-8fb9-b37b3c720e7f)

See most recent updates in the repository.
https://github.com/timejunky/Snapmaker-Information-Pool

Uncomment corresponding your modules and type YOUR OWN Z Value after calibration!

**Warning:**
> Taking over the Z value without verification may lead to harm seriously your laser, rails or bed!!!

**Warning:**
Always keep in mind to have nothing on the left rear corner of your bed. Else you should not use this start code! Define another device and follow the guide how to use your lasers from SnapMaker itself!!!

Therefore, I have written following into the code:

`; !!! Attention: Keep the left rear corner free of any height obstacles 
;                in a reactangular area of 3cm x 7cm (to left edge x to rear edge)
;                Btw, this area depends on your own module and the manner of fixation (measure and assert yourself!)`

And here is the reason why and how to adapt this area for your own/ other modules:

![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/d29a2437-26a6-4cea-ba74-608d42ddfa20)
![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/9bf81529-b114-4b89-a7ae-c2810335d4b6)


## Required changes on StartCode

### Z Values
As mentioned previously, you are urge to adapt the StartCode. Z Value for instance is depending on how you have mount your laser module and also on the type of your module (10W, 40W, ...).

### XY Values
Besides that you have to adapt X and Y corresponding to your bed. Keep in mind that this may change sligthly even if you use the Quick Snap on your bed. Thus, you may have to adapt it after remount.

You will find your values by firing the laser on e.g. 1% while the head is close enough to the bed (see z value).
Move your laser pointing to the left front corner of your bed. Afterwards transfer the values from your display to the startcode

![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/f145e245-cd3e-4d90-8c1b-01595a610d34)
![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/05a6aa33-c27a-4c67-ba26-8a05fd5dabec)

`; IMPORTANT, this is the offset you found following my laser guide!
G0 X2 Y0 F6000
; this is my adjustment which points to my laser bed at left front corner
G0 X-21 Y-17 F6000`


## Simulation Time

Currently, I use this after reading specifications and data from the firmware code. 

![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/ee64388a-c1f5-46c0-8b98-c119f95394fa)


The only hint which I got from SnapMaker is:

![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/de73098b-0262-40ed-98b9-f3a94626ac7c)

Anyway, the time is still very different.

# Laser Modul Specific Settings

The mentioned offset is specific to the used laser module.

![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/c117dd97-cc32-4c23-a126-84bd948e1dbe)

You have to put correct offset values into the **circled green area**.
It is not defined by any gCode and must be set there on demand!!!!

**Note:**
> Highlighted options are highly recommended. Whereas others like "Optimize Z moves" or "Auto-home on start-up" are up to you!

![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/2036869f-557f-408d-977d-606e7f6d63cd)

As a result, the activation of the laser offset is recommended for 20W/40W.


## Device Offset Settings SnapMaker 10W
The offset needs to be set X0 Y0 as it has an internal camera.

## Device Settings SnapMaker 20W
The offset needs to be set:
20W：X0 Y15.1

## Device Offset Settings SnapMaker 40W

![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/a8c39b1a-5050-432c-ba33-c9b52f0642db)

## Device Offset Settings Marlin 40W
![image](https://github.com/timejunky/Snapmaker-Information-Pool/assets/57675270/677d0d0e-315d-4241-bf31-6d547133e39c)

# Material Libraries

https://github.com/timejunky/Snapmaker-Information-Pool/wiki/Material-Lists-and-Libraries

See for most recent updates in the repository.
https://github.com/timejunky/Snapmaker-Information-Pool


