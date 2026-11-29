---
Title: F1 Car
Author: Feno
Slack ID: U0BJJAKK9RS
Description: It is an RC car inside the body of an F1 Car. It will include a servo and a dc motor. The servo will control the steering, and the DC motor will be connect to a gear train that will make the car a RWD. The design will be lightweight, aerodynamic (ofc) and on scale to an actual F1 Car (likely a 1:26) All of this will be controlled by an ESP-32 and controlled via phone or a custom remote if I design one.
Created at: 2026-08-15
Total Time Tracked: 24.1 Hours (I used the calc for this)(calc short for calculator btw)
---
# 2026-11-26: Closed the hole but the form had many issues

**Total time spent: 2 hours**

**Here is the [Timelapse](https://lapse.hackclub.com/timelapse/D8n6hjnpu9hZ)**

I started by adding the side wall to join the nose and the body of the car, but i didn't connect it yet because I wanted to fix the hole in the back.

![img](https://cdn.hackclub.com/01a2281a-cb5c-7811-87ae-8166da0a08df/29.png)

As i said in the last journal, the normal "fill hole" tool didn't work so I had to use a different fix. Bridge 2 edges and then fill the holes, and IT WORKED

![img](https://cdn.hackclub.com/01a2281a-cbef-7b47-9a30-67733d3b2b9f/30.png)

Well kind of... There were t-splines intersecting each other, so I fixed that by using the auto repair tool, yet it wouldn't go back to smooth display no matter what I did since then :(

So I tried fixing anything I could find wrong, and started with the roof

![img](https://cdn.hackclub.com/01a2281a-cc85-739a-9eb6-cff18b85e4a1/31.png)

If you look closely, you can see shadows! Suggesting that there are intersections, I tried to use various tool like straightening the edges, deleting intersecting splines, auto-repair again, but NOTHING WOULD WORK! It won't come back to smooth display.

So I just deleted the entire roof :D

![img](https://cdn.hackclub.com/01a2281a-cd15-7c07-bace-799f8f75f646/32.png)

And half of the car too! (which came with its own problems!)

![img](https://cdn.hackclub.com/01a2281a-cdd8-745d-83b5-f2c7a4b4b6da/33.png)

To cut the car in half like this I had to:

### 1- Straighten the edges of the front

![img](https://cdn.hackclub.com/01a2281a-ce6a-7e78-b6e3-bb1501862d6d/34.png)

### 2- Subdivide and cut the nose.

Then, there was I cut in the middle of the recording where I forgot to record again. In this uncut part, I undo-ed the auto-repair  i did in the beginning (since after I deleted half of the body it would go back to smooth display) and redone most of the previous  steps. And I split the nose and the body to find out that IT WAS THE REASON THAT IT WOULD GO BACK TO SMOOTH DISPLAY

This took 40 minutes.

Now I have this to deal with:

![img](https://cdn.hackclub.com/01a2281a-cf42-7c25-bb4a-c48cf0655d02/35.png)


# 2026-11-23: Connecting the 2 wings

**Total time spent: 1 hour**

**Here is the [Timelapse](https://lapse.hackclub.com/timelapse/ksyUDN5EJKfE)**

I tried smoothing the wing by subdividing the t-splines, but then I realised that the upper and lower part of the wings aren't connected, so I tried to extrude the edges and connect them together. Then I tried closing up the hole for the rest of the lapse yet I always had some leftover hole like this

![img](https://cdn.hackclub.com/01a2281a-ca97-7eff-9dac-f8391b61dbf0/28.png)

I DONT KNOW HOW TO CLOSE THIS

I tired welding vertexes, merging edges, deleting faces and remerging. NOTHING. I will try again tomorrow.

# 2026-11-22: Added the wings for the F1 Car
**Total time spent: 2.5 hours**

**Here is the [Timelapse](https://lapse.hackclub.com/timelapse/1pL81HBPwbz-)**

I started off by removing the old wing that I did and created an accurate sketch in reference to the canvas

![img](https://cdn.hackclub.com/01a2281a-c512-7df6-bc24-aa7c147b5c8e/21.png)

Then I extruded the sketch but ran into another issue, the wall didn't have a proper point for me to merge the wing, so I removed the wall and merged the top part of the wing with the roof.

![img](https://cdn.hackclub.com/01a2281a-c5a4-7b88-806f-8e25b83904db/22.png)

If you noticed, you will see another wing down bellow. this is because I needed to have the top and bottom part of the wing. If you noticed, you could see 2 distinct wings on one side. This is because I had to make the wing into 3 separate parts: the top, bottom and connecting wall. Before beginning the lapse, I made this sketch to follow while I'm modelling.

![img](https://cdn.hackclub.com/01a2281a-c696-7ff5-a115-a98658498287/23.png)

After that I ran into more problems, when I was merging the top wing, there were splines intersecting each other, creating errors and multiple creases

![img](https://cdn.hackclub.com/01a2281a-c769-7689-bbf8-13ca79e4c020/24.png)

So I started to delete and merge some splines (I think some footage was cut here due to network error)

Then I created a large rectangle plane and cut it to act as the connecting wall

![img](https://cdn.hackclub.com/01a2281a-c80d-750e-abc1-ca2f4c2ab60c/25.png)

Then I merged the edges to create this wrinkled monstrosity 

![img](https://cdn.hackclub.com/01a2281a-c8cd-7d1d-812c-35fd29b72a3d/26.png)

At that point I left fusion for a bit and went on with my day until it was yap time in the huddle! I asked them about their suggestions and they said to stay in box display to delete all of the imperfect rectangles. Following their suggestion, I started working to get to reach this

![img](https://cdn.hackclub.com/01a2281a-c969-7369-b89a-7e8cc20bc062/27.png)

Much smoother!  

Next thing I will be working on is the middle part for the car to connect the head to the main body

# 2026-11-20: Added some walls for the car body!

**Total time spent: 0.25 hours**

**Here is the [Timelapse](https://lapse.hackclub.com/timelapse/NwQ98h4eOjj4)**

At first, I extruded the wall of the car and cut the edges. Then I extruded the wing of the car and only cut the curved section of the car (i will attach a reference image)

![img](https://cdn.hackclub.com/01a2281a-c3a3-79b6-a89a-e2fcbcc81f28/19.jpg)

Now I have the issue with the creases. the number of creases are increasing and i dont know how to fix it. Some of my friends are suggesting using the loft tool. Although I have some experience in the loft tool in solids, I am not familiar with it in the form tools, and making a 3d sketch is very complex. I will look into this further.


![img](https://cdn.hackclub.com/01a2281a-c471-7f39-b743-8b57bec4e707/20.png)


# 2026-11-19: Fixed the rim and began w/main body

**Total time spent: 1 hour**

**Here is the [Timelapse](https://lapse.hackclub.com/timelapse/8vZ4Oiqd-aFb)**

Searched for some cool reference photos to use for the car

![img](https://cdn.hackclub.com/01a2281a-bc64-7e7e-bf54-8873dc0f75c9/15.png)

This helps me see the different "layers" for the car.

I fixed and added a hole for the steering mechanism  

![img](https://cdn.hackclub.com/01a2281a-bd84-7e7f-97ca-49dd72ad69ea/16.png)

Then I tried to design the housing for the components but when I did it a stupendous crease always shows up

![img](https://cdn.hackclub.com/01a2281a-be72-7cb0-8149-fb4fe0b943d8/17.png)

After some tinkering I kind of fixed it 

![img](https://cdn.hackclub.com/01a2281a-bf14-782a-81b1-e2cd9c62ed6e/18.png)

Next step is to complete the body.

# 2026-11-12: Added a rim for the wheels (form)

**Total time spent: 0.3 hours**

**Here is the [Timelapse](https://lapse.hackclub.com/timelapse/b7VyTRGAL3GS)**

I started designing the rim for the form where I tried joining the vertexes together first but got this:

![img](https://cdn.hackclub.com/01a2281a-bae1-791d-861c-e6fa48894c42/13.png)


Then I tired to merge edges and it worked!
But the steering mechanism is now in the way so I will try to fix that in the coming lapse

![img](https://cdn.hackclub.com/01a2281a-bbd3-764d-bdb4-ac03de2c7b1f/14.png)


# 2026-11-11: Extruded supports + added wire hole

**Total time spent: 0.5 hours**

**Here is the [Timelapse](https://lapse.hackclub.com/timelapse/JzWJulNOn_20)**

I updated the sketch to extrude the supports for the servo + added a hole in the back for the wires of the servo to go through. Tomorrow, I will try to finish a large chunk of the body of the car.

![img](https://cdn.hackclub.com/01a2281a-ba24-759b-8084-20ce25e5af53/12.png)

# 2026-11-09: Added the servo slot and fixed the arm

**Total time spent: 1.7 hours**

**Here is the [Timelapse](https://lapse.hackclub.com/timelapse/Ot3uSvWwUBRD)**

I added a servo slot, but I ran into some issues while designing.

1- <b>The Servo Arm:</b>

![img](https://cdn.hackclub.com/01a2281a-b69d-7ab4-a04f-6a8f07ac8dfe/9.png)

As you can see, the handles of the servo & the connector are touching and very close together which led me to stretch the servo arm. However, once I tried altering its sketch, I found out that the sketch is underconstrained. This is because I got this sketch from the internet as I didn't find accurate dimensions of the servo arm at the time. Thus, I had to resketch the servo arm and add constraints.

![img](https://cdn.hackclub.com/01a2281a-b7a3-7d6a-a0be-4544abe5c826/10.png)

Perfect!

2- <b>Pillars:</b>

After sketching the pillars, I extruded them to find the entire base + servo arm flipped. 

![img](https://cdn.hackclub.com/01a2281a-b8c6-7da7-8f7b-2480bc1cbc5c/11.png)

Turns out that when I extruded the pillars, I used the join function, which is okay, but during that timeline, the servo arm was in the same position as the extrusion (idk how to explain it better), so the servo arm and the base merged together. Very stupendous!   

<b>Next Steps:</b>
- Add rails surrounding the servo
- Add a hole for the servo's wire to pass through
- <i>+The steps from the last journal</i>



# 2026-11-09: Started with form modelling + new servo mount

**Total time spent: 2.5 hours**

**Here is the [Timelapse](https://lapse.hackclub.com/timelapse/gNW9JlsU9iDI)**

At first, I scaled the blueprints so that they match the size of the body, and I shortened the diameter of the wheels to 44 mm.

![img](https://cdn.hackclub.com/01a22809-60ee-7bbf-b395-4ff8956d0c29/1.png)

Then I redesigned the sketch to fit the scaled blueprint, but when I did the sketch, It wasn't perfectly centered which became a problem later in the timelapse when  creating the form.

![img](https://cdn.hackclub.com/01a22809-61c8-732b-a095-cc9b82309208/2.png)


Then, I imported a 3d model for the 130 DC motor, but I ran into some problems

![img](https://cdn.hackclub.com/01a22809-6280-786c-962f-eaf102f1df96/3.png)


Problems:
1. When I designed the handles for the rear shaft, their construction plane was created in reference to the old motor, so I had to create a new construction plane. This took a while since I was still not familiar with the  different types of construction planes.
2. The gear ratio is 1:1 which won't work for the 130 motor, and although I didn't fix this problem in this lapse, I will in the coming one.

After that, I started with creating the exterior car body (form)

![img](https://cdn.hackclub.com/01a22809-632f-738e-8026-e0c22abf7faf/4.png)


As I was creating the form, I unhid the components/bodies to see my current progress to find this:

![img](https://cdn.hackclub.com/01a22809-644d-7907-9bad-4dc1f2434167/5.png)


This little blue box is the servo, 7.5 mm above the form...

From this point, I tried to fix this issue by lowering the axis of the steering mechanism. However, I didn't consider the cover for the servo was in the way

![img](https://cdn.hackclub.com/01a22809-6514-76b1-a971-6464ede94614/6.png)


Since then, I closed the program, and went about my day until I thought of an idea; why don't we flip the steering mechanism upside down? I created a copy of the file, and tested this idea, and until now it seems doable

![img](https://cdn.hackclub.com/01a22809-65f3-78a9-9857-6cde91da3459/7.png)


As you can see here, the servo is crossing the base of the car, floating in the air.

Although now I have an idea, I don't have measurements or a way to make it realistic which led me to take some measurements and drawing to get this design (not shown in lapse)

![img](https://cdn.hackclub.com/01a22809-66eb-7c76-86c7-b84344d30520/8.png)


The servo will mostly be above the base, held by these pillars. This is an initial design, yet I could add some rails on the top to press the handles of the servo into these pillars as a tight fit. 

<b> Next Steps: </b>
- Calculate and design the gears
- Complete designing the exterior body





# 2026-10-29: Designed the RWD mechanism

**Total time spent: 3 hours**

**Here is the [Timelapse](https://lapse.hackclub.com/timelapse/tr5eodxZhZGt)**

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

**Total time spent: 4.3 hours**

**Here are the timelapses:**
1- **[Timelapse 1](https://lapse.hackclub.com/timelapse/6FbJ5SyScbTk)**

2- **[Timelapse 2](https://lapse.hackclub.com/timelapse/Lg7j64Zt-YnW)** 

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

**Here is the [Timelapse](https://lapse.hackclub.com/timelapse/PEl2DtjD5OiM)**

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

**Here are the timelapses:**

1- **[Timelapse 1](https://lapse.hackclub.com/timelapse/cpBHwJLoSHD8)**

2- **[Timelapse 2](https://lapse.hackclub.com/timelapse/hz-KozPcHrxZ)** 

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


# 2026-08-28: Improved the Wheel Connector

**Total time spent: 0.3 Hours**


1. I added some holes for the wires to go through
2. I added a strip that can slide through the connector
3. Fixed some of the measurements

NEXT STEP:
I will go outside and find the ideal thickness of wire needed for this project + find a suitable, low-friction wheel that is not plastic slop
Also I need to loose some of the connector's thickness so that I can print at a low cost and not waste too much plastic

Here is the project so far:
![image.png](https://cdn.hackclub.com/01a04961-57d3-7bf1-884a-c75fb0a48890/image.png)

# 2026-08-28: Designed a large part of the wheel connector

**Total time spent: 0.75 Hours**

**Here is the [Timelapse](https://lapse.hackclub.com/timelapse/xN6c3Xr1LMyy)**

I used this as a reference to create the connector 

![image.png](https://cdn.hackclub.com/01a04840-02a1-7574-b4e0-a69d84d0ee1f/image.png)

I tried to match the design in this picture as much as possible.