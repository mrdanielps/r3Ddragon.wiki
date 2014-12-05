Thanks to some awesome people at GBAtemp, r3Ddragon has been tested on real 3DSs and it managed to run some homebrew, although there are some issues that need to be fixed.

You can see some videos of it working [here](http://youtu.be/jN3VVh6dNQA) and [here](http://youtu.be/TmHfSS32roY).
Screenshots can be found [here](http://github.com/mrdanielps/r3Ddragon/wiki/Screenshots)

Commercial roms [seem](img/screenshot3.png) to [work](img/screenshot4.png). [Teleroboxer](img/screenshot5.png) loads the menu but crashes when [starting a game](img/screenshot6.png) (there's a memory read/write error that shouldn't be too hard to debug once I actually get some free time...)

The framerate is too low to be playable and it still needs to be optimized a lot.

At the moment it only runs when compiled as a .CIA.
Loading it as a .3dsx crashes after a few frames, when it tries to display graphics. From my testing, it seems to be triggered when reading from p_rgbPalette in the function vRenderCharacter (which is in vb_dsp.c).

If you want to try it out, you might want to change some configuration options in [vb_set.c](https://github.com/mrdanielps/r3Ddragon/blob/master/source/vb_set.c):
* Changing DSPMODE to DM_3D (or adjusting the slider in the menu) enables 3D (but runs slower).
* Changing FRMSKIP enables frameskip.
* Setting PALMODE to PAL_RED (or pressing L/R in the menu) enables the red palette (for those who like to [play golf in red fields](http://youtu.be/OyVAp0tOk5A?t=10m46s). Just like in real life, right?)