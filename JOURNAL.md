---
title: "F1 Car"
author: "Feno"
description: "It is an RC Car controlled with an esp32"
created_at: "2026-08-15"
---

# 2026-10-29: Designed the RWD mechanism

**Total time spent: 3 hours**

At first, I tried to find all the components I need for this project from 5 different stores, and here are most of them:
- TP4056 (LiPo charger module)
- TB6612FNG (Motor driver)
- MT3608 (Boost converter)
- ESP32-C3 Super Mini (or ESP32 dev board if this is not in stock)
I have 2 main issues:
1. I cannot find a motor with a gearbox that provides a suitable rpm in range of 500-1500. All of them are below 100 with a high torque. Although torque is important, I need a good balance of RPM and torque so that the F1 car doesn't drive too slow (that would be an embarrassment)
2. I cannot find the 45mm wheels for the N20 motor, which has the perfect diameter for the car to be in scale. I can only find the 65 mm wheels which will make the car out of proportion and ruin the body's shape

For this design, I used the N20 motor and 65 mm wheels for now. The N20 motor is out of stock in my region.

I started by modeling the motor and the holders for the axis
![image.png](https://cdn.hackclub.com/01a1876b-1688-7a8e-af13-23c288ea1f9b/image.png)

Then I added the bearings and shaft
![image.png](https://cdn.hackclub.com/01a1876c-0be4-7510-ba9e-1b737416c98d/image.png)
After that, I started thinking about the gear ratio for this design. The N20 motor simulated here as 1000 RPM with a supposed torque of 0.8 kg*cm. With a 1:1 gear ratio, we can calculate the speed if the wheel diameter is 65 mm. 

Formula: speed(mm/min) = (RPM/extra gear ratio) * dimeter * pi

(1000/1) * 65 * pi = 65000pi

speed (km/h) = 65000pi * (60/1,000,000) = 12.3 km/h

Not bad!

So I modeled the gears
First try:
![image.png](https://cdn.hackclub.com/01a1877c-3096-702e-bcd8-5ab11896662e/image.png)
Second try:
![image.png](https://cdn.hackclub.com/01a1877c-e151-79bb-99e1-46f39152695b/image.png)
Now it was time to add a shaft collar for one gear and a D-shaft hole for the motor gear. 
![image.png](https://cdn.hackclub.com/01a1877f-81df-7dbc-8d13-e71dd4aeb353/image.png)
I will add a heat-set insert for an M3 screw. The reason I will print a shaft collar and not buy one is because they are........OUT OF STOCK
Then I tried to find a 3d model for the F1 car body to modify but found only one which was too big.
![image.png](https://cdn.hackclub.com/01a18784-0fdb-7e83-9c42-9a7d1e020c73/image.png)
So I will design my own car body

After some searching, I found a "blueprint" for the McLaren MCL38 and adjusted its size to fit my car. But of course the wheels are too big and a little out of proportion
![image.png](https://cdn.hackclub.com/01a18785-ff5d-7099-af5f-7cc699f810ef/image.png)



# 2026-10-24: Finalized the steering mechanism and started on the car body

**Total time spent: 4 hours 20 minutes**

After a lot of research, I realized that the old steering mechanism was unreliable and inefficient.
1. It depended on wires to connect everything together. Thus, not only could the mechanism fall apart at any moment, but also so wires were not strong enough for steering
2. The moving parts do not feature a housing for a ball bearing which will cause too much friction for the servo to handle properly
3. The measurements are all estimated without any consideration for real parts
I found a better version of the ankermann steering mechanism and started sketching the design.
![WhatsApp_Image_2026-10-22_at_5.05.58_PM.jpeg](https://cdn.hackclub.com/01a16e14-174e-7724-99bd-c35b1b5399cb/WhatsApp_Image_2026-10-22_at_5.05.58_PM.jpeg)
![WhatsApp_Image_2026-10-22_at_5.34.53_PM.jpeg](https://cdn.hackclub.com/01a16e14-69da-77b5-a409-2e33593d2aa4/WhatsApp_Image_2026-10-22_at_5.34.53_PM.jpeg)

This is the initial design (Lapse is called "Ankermann Steering Mechanism")
![image.png](https://cdn.hackclub.com/01a16e0f-44ab-7155-afea-36bf6355ff31/image.png)


In the next day, I realised that I need to add a proper housing for the ball bearings, model the rods and wheels to see the size of the mechanism and add a hex nut housing for the connection between the servo arm and the connector itself. So I added these features, and I redesigned the axles and connector to fit the new features.
This is the finalized design.
![image.png](https://cdn.hackclub.com/01a16e13-0cc8-7169-9cfd-925b4234f768/image.png)

After talking with some people, they gave me a suggestion of creating the body as a race car which gave me the idea of designing it like an F1 car rather than a dull 3d printed block
![WhatsApp_Image_2026-10-24_at_4.26.11_PM.jpeg](https://cdn.hackclub.com/01a16e17-54ea-7370-a041-7ed8d152ca88/WhatsApp_Image_2026-10-24_at_4.26.11_PM.jpeg)
In this design, the steering mechanism will mostly be on the outside to give the car its shape, and the car will be a rear-wheel drive where I will add a DC motor on the back with a spur gear that will drive the main shaft as designing a differential on 3d printed parts will be too risky for now.
To maintain the look of an F1 car, the spur gear and shaft will be on the outside of the car.
I started by creating the cover for the servo and pivots with dedicated holes for the servo's screws 
![image.png](https://cdn.hackclub.com/01a16e1f-a109-78cb-ba57-b9667a0e0076/image.png)

Then I moved on designing the base but it is still a work in progress
![image.png](https://cdn.hackclub.com/01a16e21-9686-7414-9eb4-b14d9977600b/image.png)
![image.png](https://cdn.hackclub.com/01a16e22-185b-7a6c-853e-f2637bcb0d93/image.png)

# 2026-08-31: Fixed the measurements!

**Total time spent: 1 hour**

1. I imported a ready made servo motor so that I don't waste time manually making it (here is the [link](https://grabcad.com/library/sg90-micro-servo-9g-tower-pro-1))
2. Added it to my mechanism and I was so surprised that the measurements for the length of the mechanism was too short
![image.png](https://cdn.hackclub.com/01a057a4-78b7-7298-a183-b183b39c05a4/image.png)
3. Started to fix the length but the "other axis wheel" was not making me change its length so I had to make its sketch all over again (even though it wasn't overconstrainted but there were 2 of the same sketches)
4. Moved the components to see the final outcome
![image.png](https://cdn.hackclub.com/01a057a7-85b2-7c52-84c4-915653444de3/image.png)
5. Started to make the joints for the servo motor but i soon realised there is not a reliable way to sketch a connection between the motor and the axis
![image.png](https://cdn.hackclub.com/01a057a8-c78a-7bdd-8e21-f19f377edbe2/image.png)

NEXT STEPS:
1. Create a connection between the motor and axis
2. Create a connection between the 2 axis
3. Create a connection between the axis and the connector
4. Add joints to everything

# 2026-08-29: Completed the 3D Printable Parts for the Turning Mechanism

**Total time spent: 3 hours**

1. I got a wheel and measured its dimensions to see if it fits the project
2. Tried different screws and metal rods to see what fits best
3. Took the measurement of the preferred screw
![image.png](https://cdn.hackclub.com/01a05008-5ef9-78e9-a38e-fc2a9699aaef/image.png)
<i> Image of the screw and the wheel (I'll get a bigger screw) </i>
4. Modified the turning mechanism to be more simplified and accurate
5. Fixed most of the measurements that have to do with the mechanism
6. Drew a simple draft of the mechanism
![image.png](https://cdn.hackclub.com/01a05009-b459-7850-92ea-bacf45b0ee60/image.png)
<i> Image of the drawing (I couldn't draw a side view of the connector) </i>
8. Built the complete mechanism using fusion (I'm starting to hate this stupid software)
9. After many reiterations I finally settled on a final design
![image.png](https://cdn.hackclub.com/01a0500b-700d-7423-aad6-f121b67f9733/image.png)
ONE LAST THING: While I was working my internet quota ended, so that is why there are 2 lapses with a 30 minute cut in the middle :(

<b>NEXT STEP:</b>
1. Add joints to simulate the movement
2. Add a servo in the model to see if it will fit
3. Add A holder for the servo

# 2026-08-29: Improvement 2 for the wheel connector

**Total time spent: 20 minutes**

[content missing due to database mishap]

# 2026-08-28: Improved the Wheel Connector

**Total time spent: 18 minutes**

1. I added some holes for the wires to go through
2. I added a strip that can slide through the connector
3. Fixed some of the measurements

NEXT STEP:
I will go outside and find the ideal thickness of wire needed for this project + find a suitable, low-friction wheel that is not plastic slop
Also I need to loose some of the connector's thickness so that I can print at a low cost and not waste too much plastic

Here is the project so far:
![image.png](https://cdn.hackclub.com/01a04961-57d3-7bf1-884a-c75fb0a48890/image.png)

# 2026-08-28: Designed a large part of the wheel connector

**Total time spent: 45 minutes**

I used this as a reference to create the connector ![image.png](https://cdn.hackclub.com/01a04840-02a1-7574-b4e0-a69d84d0ee1f/image.png)
I tried to match the design in this picture as much as possible.

