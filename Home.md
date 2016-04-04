# Welcome to the TPS wiki! 
## Telescope Positioning System

Right now, the projects first steps will be to indicate the telescope position. As we move forward, motorized positioning will follow. See the project phases listed below.

The pictures in the file listing show the printed test stand for the SA5048B rotary position sensor and the OLED which shows the angle. It's a tiny display, but incredibly clear. This display also has no backlight, so it doesn't give a glow - a fairly good thing when trying to look at stars in the sky. I may find a piece of red plastic to put over it if the color is really a problem. I also have pictures showing the connected circuit to a Raspberry Pi 3 board. Both the position sensor board and the OLED connect via the I2C bus. If anyone is interested, I will post the SCAD and STL files for the stand and the knob. These are very basic shapes, so they are nothing to brag about. They are also specific to the small breadboard I use to mount the sensor.

**Phase 1:** Position Indication

**Phase 2:** Deep-sky Object look up tables and automation

**Phase 3:** Automated control and clock drive tracking

**Phase 4:** Astrophotography

**The story behind this project**

I have been a star gazer for many years. My first telescope was a small pull out model, meant for field watching, such as birds, etc. I think I was eight years old when I got that, don't know where that one went. Fast forward about ten years - I purchased a Celestron C90, which doubled as a 1000mm camera lens for my Olympus OM-10 SLR camera. Photography is another one of my interests. For the first time I saw Jupiter and its four visible moons and Saturn. They were so small, but it was incredibly exciting. Fast forward another 30+ years - married, kids, kids grown up and moved out, wife Debbi and I still love watching the stars. Debbi comes back from a trip with a small Tasco telescope, and boom, we are hooked. A couple more years roll by and I decide to up our game - we purchase an Orion XT10 Classic Dobsonian. For those of you who don't know, this is a 10" reflecting Dobsonian telescope. It dwarfs everything I have had in the past. What's nice is it is still portable, although this model has no automation, no computerized mounts. And, to my disappointment, Orion did not offer an upgrade. You just move it with your hands to find what's up there. Don't get me wrong, this is a great telescope and it was as much as the budget could handle. It is truly amazing to see the planets and the deep sky objects we have found. What does take a bit of a toll on a stargazing evening is finding that elusive object - swinging back and forth, finally losing track of where you are and having to start over again. I realized at this time, I had to take matters into my own hands and work on a way of tailoring our experience. As I had already been involved with computer based sensor networks, I pledged to myself that I would make a computer assisted system for our telescope. And if we want to even be contenders in a Messier Object party, we have to get good and quick at finding deep sky objects.
