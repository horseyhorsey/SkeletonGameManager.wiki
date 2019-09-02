## Visual Pinball - SGM new game setup

---
#### SGM: = SkeletonGameManager
#### VP: = Visual Pinball

----

SGM: Create new EmptyGameVP name it VpTest

Load the game

Export > Full Table Script

----

Create new blank VP table and create the following Table Objects

* 	Create a timer PinMameTimer "Not Enabled" "Timer interval" 1
* 	Create a timer PulseTimer "Enabled" "Timer interval 40"
* 	Add a collection called 'AllLamps'. Table > CollectionManager
* 	Rename the ShooterLane trigger to sw41
---

SGM: Game > Browse
Open VP_ScriptFull.txt and copy the contents
VP: paste in script

Script Adjustments:

	Replace the trough script:
	
		'Create trough and any ballstacks etc
		Set bsTrough = New cvpmBallStack
		bsTrough.InitSw 0, 84, 83, 82, 81, 0, 0, 0
		bsTrough.InitKick BallRelease, 90, 8
		bsTrough.Balls = 4
		bsTrough.CreateEvents "bsTrough",  Drain
		bsTrough.InitEntrySnd "Drain", "Solenoid"
		bsTrough.InitExitSnd "popper_ball", "Solenoid"
		
	Replace the callback:	
		SolCallback(13) = "bsTrough.SolOut"			
		
	Replace this section:
		Const UseLamps = True ' This enables the Core.vbs to update 
		'Set LampCallback = GetRef("UpdateMultipleLamps") ' This empty callback uses Core.vbs do the lamp updatesSub UpdateMultipleLamps : End Sub ' Use this to do other things when lamps changed
		Dim GIon, lamp ' Williams has GI you can use from proc
		'Set GICallback = GetRef("UpdateGI") ' This empty callback uses Core.vbs do the lamp updatesSub UpdateGI(giNo, stat)  Select Case giNo
		'    Case 0 GI_low(abs(stat))
		'    Case 1 GI_mid(abs(stat))
		'    Case 2 GI_hi(abs(stat))
		'  End SelectEnd Sub
		'
		'Sub GI_low(enabled) : End Sub
		'Sub GI_mid(enabled) : End Sub
		'Sub GI_hi(enabled) : End Sub				

---

### Create VP-PROC game map. vp_game_map.yaml

    VpTest:
      path: /../games/VpTest
      kls: Game.Game
      yaml: /../games/VpTest/config/machine.yaml` 

Run the game in VP  