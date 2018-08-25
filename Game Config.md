### SkeletonGame.com

[SkeletonGame.com config.yaml Guide][sgconfig]
[sgconfig]: http://skeletongame.com/step-2-config-and-machine-yaml-files/


----------


![text](img/config_yaml.jpg)

##Saving config.yaml
Saving isn't automatic. The Save button is at the bottom right. See image.

## Paths
	
See ToolTips

## Display

See ToolTips

## Audio

See ToolTips

## Default Modes

See ToolTips

## Switch Matrix Tool

This tool will get a lot of use and it's in my workflow for recordings and such. It made sense to implement into the UI to launch as and when. Usually I'd end up with quite a few bat files for launching these, but now prefer to keep the Layout and PF local in the game directory. 

**SwitchMatrixClient** = Path to the python file. The default will be 

	C:\P-ROC\GuiTool\switchMatrixClient.py

**Layout File**	= Path to the layout for the matrix.

**Playfield** = Path to the playfield image used in the matrix

**Note**\**: To run exported machine.yaml's as lists in the OSC Switch Matrix you need list support from the following fork.

[https://github.com/horseyhorsey/OscSwitchMatrixGUI](https://github.com/horseyhorsey/OscSwitchMatrixGUI)

SwitchMatrix can be launched from the Tools menu.

## Keyboard Switch Map

Pushing keys whilst focused on the game window can be used for testing. Here you able to map switches to SDL Key codes.

The following is an example export. SDL Key: SwitchName

	  7: down
	  9: enter
	  6: exit
	  8: up
	  1073742049: flipperLwL
	  1073742053: flipperLwR
