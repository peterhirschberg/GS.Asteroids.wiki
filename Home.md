# Welcome to the GS.Asteroids Wiki

### An Asteroids clone for the Apple IIgs computer

*This project is currently a work in progress*

Special thanks to Jeremy Rand for his invaluable help and advice, his [build pipeline](https://github.com/jeremysrand/Apple2BuildPipeline), and his inspiring Centipede clone "[BuGS](https://github.com/jeremysrand/BuGS)".

##### **GS.Asteroids uses sound code from Jeremy's [BuGS](https://github.com/jeremysrand/BuGS) project.**

## Keys
**OPTION** - rotate left

**COMMAND** - rotate right

**ENTER** - thrust

**SPACE** - fire / respawn / start game

**H** - hyperspace

**Q** - quit game

**F** - toggle between "Fast" and "Fancy" graphics

**P** - toggle pause

**Q** - quit game

Note that due to hardware limitations on the GS, you cannot fire and thrust at the same time. Thrust and fire also use the machine's key repeat settings. It's weird, I know. I will look into joystick support to try and get around this somewhat.


## Hardware requirements

GS Asteroids has two graphics modes that you can toggle between:

 - "Fast" - graphics are optimized for speed and running on a stock Apple IIgs.
 - "Fancy" - enhanced graphics for machines with an accelerator card.


## TODO

- [X] hit test player against saucers
- [X] hit test player missiles against saucers
- [X] add small saucers
- [X] Base small/large saucer selection on score, etc
- [X] have saucers aim at player
- [X] when respawning level, add another asteroid
- [X] extra lives
- [X] game over when ships are gone
- [X] general difficulty ramp up as score goes up
- [X] num ships display
- [X] attract mode
- [X] allow quitting program
- [X] add hyperspace
- [X] sound
- [X] add intro screen


FUTURE
- [ ] joystick support
- [ ] application icon
- [ ] pause/unpause looped sounds when game is paused
- [ ] move remaining C code into ASM
- [ ] generate a random number lookup table
- [ ] color/B&W toggle?
- [ ] high scores
- [ ] look at additional line drawing performance improvements (reference https://fadden.com/apple2/misc.html#linedraw and https://skunkworks.kangaroopunch.com/skunkworks/joeylib/-/blob/master/joeylib/src/jIIgs.asm#L382)
