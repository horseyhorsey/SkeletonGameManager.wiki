## Switches

![text](img/machine_sw_shooter.jpg)

**Switch Number** = S11

**Switch Type**	  = Normally open / Normally closed.

**VP Switch Type** = This is read when exporting a script for use in the simulator Visual Pinball.

- **None** = Doesn't export to script
- **Normal** = Creates a standard Sub routine for switch hits. Creates snippet to invoke the Controller with this switch number.
- **PulseSw** = Switches like targets, slings and bumpers would use this just for the hit event because unhit isn't needed.
- **Scoop** = Creates a ball stack in script
- **VUK** = Creates a ball stack in script which fires the ball up.
- **Saucer** = Creates a saucer in script
- **Spinner** = Spinners use Spin() instead of Hit()

**Switch Name** = "startButton". Don't use spaces in the name, even underscores may not work. The shooter_lane does here because SkeletonGame uses the Switches tag instead.

**Switch Tag** = Tags are used for certain elements of SkeletonGame. Notably the early_save tag for the BallSaveMode and shooter for use by the Trough

**Switch Label** = Custom Label

**Ball Search Stop** = Stops the Ball Search. For example would be used when ball entered a saucer or similar to stop the search.

**Ball Search Reset** = Resets the ball search time. Most switches I would use the reset on.

***All switches name "NOT USED" will not be exported into the machine.yaml.***

Pushing Toggle switches send an OSC message to the game if running. Not very desirable to do so here because you spend more time looking for the switch to press :)

## WPC Example - EmptyGameVP

### Switch Matrix:

![text](img/machine_switch_wpc.jpg)


## PDB Example

### SW-16 boards named with SD prefix:



![text](img/machine_switch_pdb.jpg)
