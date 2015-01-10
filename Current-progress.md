Thanks to some awesome people at GBAtemp, r3Ddragon has been tested on real 3DSs and it managed to run some homebrew, although there are some issues that need to be fixed.

You can see some videos of it working [here](http://youtu.be/jN3VVh6dNQA) and [here](http://youtu.be/TmHfSS32roY).
Screenshots can be found [here](http://github.com/mrdanielps/r3Ddragon/wiki/Screenshots)

Commercial roms [seem](img/screenshot3.png) to [work](img/screenshot4.png). [Teleroboxer](img/screenshot5.png) loads the menu but crashes when [starting a game](img/screenshot6.png) (there's a memory read/write error that shouldn't be too hard to debug once I actually get some free time...)

The framerate is too low to be playable and it still needs to be optimized a lot.

Now works on Ninjhax.

If you want to try it out, you might want to change some configuration options in [vb_set.c](https://github.com/mrdanielps/r3Ddragon/blob/master/source/vb_set.c):
* Changing DSPMODE to DM_3D (or adjusting the slider in the menu) enables 3D (but runs slower).
* Changing FRMSKIP enables frameskip.
* Setting PALMODE to PAL_RED (or pressing L/R in the menu) enables the red palette (for those who like to [play golf in red fields](http://youtu.be/OyVAp0tOk5A?t=10m46s). Just like in real life, right?)

**Update 27/12/2014:** After spending several days rewriting most of the interpreter core in assembly I noticed it wasn't giving that much of a speed boost (although I'm not sure yet because it's not working properly), so I wondered if it was worth it to continue with it or whether I should start thinking of writing a dynamic recompiler. If I do, that will probably take a lot of time (and I'm going to be busy these days). Besides, my 3DS just broke and if I take it to repair I won't be getting it back until at least mid-January.

**Update 10/1/2014:** I continued working on the assembly interpreter up to the point where it follows the same path as the old core (but it doesn't output any graphics) and the speed increase is minimal (about 3 fps from what I've tested), although it could still be optimized a little bit more. I don't think it's worth it to continue at this point, so I should start thinking on that dynarec...