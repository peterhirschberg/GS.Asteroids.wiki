# Welcome to the GS.Asteroids Wiki

### An Asteroids clone for the Apple IIgs computer

*This project is currently a work in progress*

Special thanks to Jeremy Rand for his invaluable help and advice, his [build pipeline](https://github.com/jeremysrand/Apple2BuildPipeline), and his inspiring Centipede clone "[BuGS](https://github.com/jeremysrand/BuGS)".

## Keys
**OPTION** - rotate left

**COMMAND** - rotate right

**ENTER** - thrust

**SPACE** - fire / respawn

**P** - toggle pause

**Q** - Quit game

Note that due to hardware limitations on the GS, you cannot fire and thrust at the same time. Thrust and fire also use the machine's key repeat settings. It's weird, I know. I will look into joystick support to try and get around this somewhat.

_Also note there is no way to quit the game yet short of resetting the machine. Working on it. :-/_

## Hardware requirements

This game currently requires a machine running at at least 8mhz, so unfortunately an accelerator card is required. It will throttle itself above 8mhz so if you are running it in an emulator, just set it for "Unlimited".

## TODO

- [ ] hit test player against saucers
- [ ] hit test player missiles against saucers
- [ ] add small saucers
- [ ] have saucers aim at player **(IN PROGRESS)**
- [ ] when respawning level, add another asteroid
- [ ] extra lives
- [ ] game over when ships are gone
- [ ] general difficulty ramp up as score goes up
- [ ] num ships display
- [ ] attract mode
- [X] allow quitting program
- [ ] add hyperspace
- [ ] sound
- [ ] move C code into ASM
- [ ] joystick support
- [ ] fix problems with keyboard controls
- [ ] generate a random number lookup table

OPTIONAL
- [ ] color/B&W toggle?
- [ ] high scores
- [ ] look at additional line drawing performance improvements (reference https://fadden.com/apple2/misc.html#linedraw)
