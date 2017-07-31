The most complicated part of the electronics is the power supply. I wanted blast to be able to operate plugged into mains as well as contain a battery for mobile operation. Internally, two different voltages are required, namely 12V for the amplifier and the LED and 5V for the RPi and DAC. 

As a battery, I opted for a USB powerbank, as theses devices have all required protection and regulation circuits integrated and are relatively cheap to come by, even at high capacities. Of course it needs to be able to deliver enough current, but the modern ones usually squeeze out more than 2A per port, which is plenty for normal audio volumes.
So, during battery operation, the 5V output from the powerbank needs to be stepped up to 12V for amplifier and LED. Nowadays, you can use a small step-up converter board for this, completely assembled and ready to go. I ordered mine from China and it was extremely cheap, somewhere in the area of 0.50€/piece. It is able to ouput 2A, so there's enough headroom, as the fully driven amplifier only sucks in about 1.5A, and usually it will require no more than 500mA.
Ok, that's the battery mode, but what about mains operation?

On top of the actual load comes the charging current for the powerbank, which is 2A. So, if I had gone for a 5V mains supply, I would have needed a maximum output current of more than 5A. Although power supplies like that do exist, I went for a cheaper, but more complicated solution in the form of a 12V/5A supply. In retrospective, I probaly should have stayed with the 5V, but what the heck, it works now and I saved ~10€.
So, in mains operation mode, I need to step down the 12V to generate 5V. Again from China I got some step-down converters for 0.60€/piece. One of these little critters delivers the juice for the amplifier and the LED, another one is for charging the powerbank. Each step-down converter can deliver 3A. I first tried using only one, but it got so hot it melted the hot glue I used to glue it into the housing. So, two step-down converters it is.

How is all this stuff wired together now? That's where it gets kind of complicated. Have a look at this ascii drawing. It shows the 2PDT switch bottom up. It has six pins and two positions. In the first position, 1-3 and 2-4 are contacted, in second position 3-5 and 4-6 likewise.

        12V    5V
       ___________ 
      |           |
    1-|--O     O--|-2
    3-|--O     O--|-4
    5-|--O     O--|-6
      |           |
       ----------- 

Here's a list of what is connected to the pins (everything only "+", ground is common and never switched):
1. Mains, step-down #1 & #2 input
2. Step-down #1 output
3. Amplifier input, LED 
4. RPi, DAC
5. Step-up output
6. Powerbank output

So, the actual load is connected to the middle pins (3,4). But won't there be voltage on these pins regardless of the switch state? No, are two nother "switches" in the system. When there is voltage at the powerbank _input_, it switches off its outputs. This is actually done for longevity of the LiIon cells inside the powerbank, but I make use of it this way.
The other "switch" is the power plug itself.

This means, in _mains operation mode_, in the_first_ position of the switch, amp and LED are powered directly from mains, RPi and DAC are powered from step-down converter #1 and powerbank is charged by step-down converter #2.
In _second_ position, RPi, DAC, amp and LED do not get any voltage, but powerbank is still charged, as converter #2 is wired directly to pin 1, which has voltage as long as the PSU is plugged in. So first position is "ON" (and charging), second position is "OFF" plus charging.

When you pull the plug, you enter _battery operation mode_. Now _first position_ means "OFF", as there is no voltage whatsoever at pins 1 and 2 and thus, also no voltage at 3 and 4, where the loads are wired to.
_Second Position_ brings 5V from pin 6 to pin 4 and through the step-up converter 12V from pin 5 to pin 3. So this position means "ON".

A smart ass might point out a design flaw, saying that in battery operation mode, the step-up converter will always draw a small current from the powerbank, even when switch is in position 1 ("OFF"). But here the powerbank design comes in handy once again. The idle current of the converter is so small, that the powerbank switches off its outputs by itself.
But this leads to another problem. The powerbank does not switch itself on once you connect a load. You have to either plug in the micro USB plug physically (not an option) or push a little button on the side of the powerbank. Once I noticed that behavior, I thought of taking apart the powerbank and shortwiring this switch and thinking of something clever to avoid the idle current of the converter. But than I opted for a much simpler but very effective solution:

![](https://github.com/metalmax83/blast/blob/master/Pictures/IMG_20170727_201504.jpg)

I just drilled a hole in the top, so you can reach the button from outside. °_°
