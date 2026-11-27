# EN-EL10 charger

**Bring your point and shoot camera back to life, that's if the charger is dead :p**

---

## What is this project?

I found my family's old camera in a drawer, and I want a vintage camera, so as the first thing everyone does with a camera, I charged the battery~ I OPENED THE CAMERA ToT,

![Camera opened](media/camera%20opened/image.png)
![Camera opened](media/camera%20opened/image-1.png)
![Camera opened](media/camera%20opened/image-2.png)
![Camera opened](media/camera%20opened/image-3.png)

then I thought "Wait a second, what if the battery is dead?", then I checked the voltage with a multimeter and voila, the battery was at 0.03 volts, but I had put it to charge, then why didn't it charge? So I checked with the multimeter (the charger main cable is AC current, please make sure to check the leads with continuity and cable plugged out) and it turns out it doesn't work, so I thought, I'll make the charger, if the camera still doesn't work then I'll look forward in the camera.

---

## Fixing the camera charger I already had (failed)

so after that I opened the camera and looked inside and it was a very old PCB, with big resistors and diodes, can't blame em, it's 17 years old, as old as me, but yea I couldn't find the problem, (I didn't lapse this ToT).

---

## Making the charger

so at first I started with all the things I learnt from opening the old charger, it used pins that are conductive so when the battery is put in space, it forced in place and makes a good contact,

![Pin illustration](media/illistration/f6a71fd9-9451-4685-820c-a8f15c0d0968.sketchpad%20(1).png)

like this

so I designed this

![Design illustration](media/illistration/illitration%202%20.png)

and made it in CAD ([lapse](https://lapse.hackclub.com/timelapse/ZiS325HHBFvG)) and then printed it but it had

![First print issue](media/photos/image.png)

so I worked on them, (I didn't lapse the assembly ToT) and printed it,

![Printed parts](media/photos/DSCN3934.JPG)

and assembled it but the charging port was there with hopes and prayers and everything was hard to do but the battery, (I didn't take lapse cus I thought it would be a 10 min job but it took me 3 hours ToT)

![Battery in the cradle](media/photos/DSCN3931.JPG)

but it charged the battery and finally I held my breath and put the battery in the camera AND IT WORKEDD i was so happyyyy

![Battery getting charged](media/photos/IMG20261123223831.jpg)

that is battery getting charged but I thought let's improve it a little more I didn't like the open back so I redesigned again ([lapse](https://lapse.hackclub.com/timelapse/gDcWkcd7ygnP)) and printed and assembled it ([lapse](https://lapse.hackclub.com/timelapse/YJucF-B9Xx3N)) all the electronics remained the same

![Redesigned body](media/photos/IMG20261123234538.jpg)

this was all, but I had to resolder and failed miserably ([lapse](https://lapse.hackclub.com/timelapse/pohwAjjofp9s)) and while soldering I knocked off a few resistors and the pads were small and my soldering iron didn't heat up properly so it was a big mess

![Soldering mess](media/photos/IMG20261124024440.jpg)

and like the resistors side to side and in my effort to solder them back I merged all the pads and the board is effectively dead XP (dead emoji not XP)

![Dead board](media/photos/dead%20res.png)

then I had to make some changes and make a hat, first I removed the charging board from my old project ([lapse](https://lapse.hackclub.com/timelapse/NOY_SiSL0NGK)) then I made the new hat ([lapse](https://lapse.hackclub.com/timelapse/au9QLn1uInzu)) and the place where I can put the USB port broke so I had to do it again ([lapse](https://lapse.hackclub.com/timelapse/BodhSowjKcCj)) and assembled it and it looked like a prototype but it worked

![Prototype](media/photos/IMG20261124035734.jpg)

and it was good enough but not finished so I had to redesign once more, here's me doing a tear down ([lapse](https://lapse.hackclub.com/timelapse/xjB_1Kk8ocSM)) and redesign ([lapse](https://lapse.hackclub.com/timelapse/s10Q6Cqr5Y3N)) and then came the final assembly ([lapse](https://lapse.hackclub.com/timelapse/GVwVN45t4aXp)) and I was finally done!

---

## BOM

| Item | Qty | Cost (USD) |
| --- | --- | --- |
| PLA filament (1 kg spool) | 1 | ~$6.32 |
| TP4056 | 1 | ~$0.16 |
| USB-C breakout | 1 | ~$0.19 |

Total cost is $6.67

---

## Gallery

![Gallery 1](gallary/IMG20261127230539.jpg)
![Gallery 2](gallary/IMG20261127230546.jpg)

---