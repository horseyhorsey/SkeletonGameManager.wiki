## Pyprocgame - Exports

### Switch Methods

Creates pyprocgame switch methods. This is useful when just starting a new game and using them in the BaseGameMode.  You then have handlers for each switch with no typing :)

Exports to:

	pyprocgame_switch_hits.py

## Visual Pinball - Exports

### Switch Method vbs Snippets

Creates Switch Sub routines depending on the switch type set.

Exports to:

	VP_switch.txt

### Solenoid Callback snippets

Creates Solenoid callbacks for your coils in machine.

Exports to:

	 **VP_coil.txt**

### Full table script

Creates a full VBScript to use in Visual Pinball. See the machine configuration switch button to set the VP export switch type.

*This is not without some work and minor teaks to do, but it saves a tonne of time getting up and running to your machine.*

- Picks up on your trough switches and builds a BallStack named bsTrough
- BallStacks, VUK, Scoops are also created in the init method of VP depending on switch type set.
- Creates Switch Sub routines depending on the switch type set.
- Creates Solenoid callbacks for your coils in machine.
- Lamps or LEDs are used depending on MachineType. PDB defaults to LED.

The script can be pasted and used in VP's default game (or any of your choosing) and will help you get up and running faster than the usual.

Exports to:

	 **VP_ScriptFull.txt**

##### Template used to create table script
[Table Script Template](https://github.com/horseyhorsey/SkeletonGameManager/blob/develop/Modules/SkeletonGame.Engine/VpScript/script_template.vbs)