The most complicated part of the electronics is the power supply. I wanted blast to be able to operate plugged into mains as well as contain a battery for mobile operation. Internally, two different voltages are required, namely 12V for the amplifier and the LED and 5V for the RPi and DAC. 

As a battery, I opted for a USB powerbank, as theses devices have all required protection and regulation circuits integrated and are relatively cheap to come by, even at high capacities. Of course it needs to be able to deliver enough current, but the modern ones usually squeeze out more than 2A per port, which is plenty for normal audio volumes.
So, during battery operation, the 5V output from the powerbank needs to be stepped up to 12V for amplifier and LED. Nowadays, you can use a small step-up converter board for this, completely assembled and ready to go. I ordered mine from China and it was extremely cheap, somewhere in the area of 0.50€/piece. It is able to ouput 2A, so there's enough headroom, as the fully driven amplifier only sucks in about 1.5A, and usually it will require no more than 500mA.
Ok, that's the battery mode, but what about mains operation?

On top of the actual load comes the charging current for the powerbank, which is 2A. So, if I had gone for a 5V mains supply, I would have needed a maximum output current of more than 5A. Although power supplies like that do exist, I went for a cheaper, but more complicated solution in the form of a 12V/5A supply. In retrospective, I probaly should have stayed with the 5V, but what the heck, it works now and I saved ~10€.
So, in mains operation mode, I need to step down the 12V to generate 5V. Again from China I got some step-down converters for 0.60€/piece. One of these little critters delivers the juice for the amplifier and the LED, another one is for charging the powerbank. Each step-down converter can deliver 3A. I first tried using only one, but it got so hot it melted the hot glue I used to glue it into the housing. So, two step-down converters it is.

How is all this stuff wired together now? That's where it gets kind of complicated.

`      ___________ 
      |           |
    1-|--O     O--|-2
    3-|--O     O--|-4
    5-|--O     O--|-6
      |           |
       -----------
`

