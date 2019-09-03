# Visual Pinball - SGM new game setup

---
##### SGM: = SkeletonGameManager
##### VP: = Visual Pinball

----

## SGM: 

* Create new EmptyGameVP name it VpTest.
* Load the game
* GameConfig > Display > Set scale 3x
* View > Machine
* Rename S85 > S87 to "NOT USED"
* Save and Menu > Export > Full Table Script

----

## Create new blank VP table and create the following Table Objects

* 	Create a timer PinMameTimer "Not Enabled" "Timer interval" 1
* 	Create a timer PulseTimer "Enabled" "Timer interval 40"
* 	Add a collection called 'AllLamps'. Table > CollectionManager
* 	Rename the ShooterLane trigger to sw41
---

SGM: Game > Browse
Open VP_ScriptFull.txt and copy the contents
VP: paste in script

Script Adjustments:
			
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
      yaml: /../games/VpTest/config/machine.yaml

Run the game in VP  

---

## Wiring up the Outlanes

> Editing python files you need to be aware of indentation.

> To save time after you make python mode file changes would be to run the game from SGM. Game > Run

> Logs to the `game/logs` directory

SGM:

* View > Machine
* S21 S22 are our Outlanes. Make these switches have a ball search reset and tagged with early_save
* Export > Pyprocgame > Switch Methods
* Export > Visual Pinball > Switch Methods

GameMode:

* Open pyprocgame_switch_hits.py that was exported to the game folder.
* Copy the methods into the `my_modes/BaseGameMode.py` file.


        def sw_outlaneL_active(self, sw):         
            return procgame.game.SwitchContinue
        def sw_outlaneR_active(self, sw):
            return procgame.game.SwitchContinue

* Add a score to each method

        def sw_outlaneR_active(self, sw):
            self.game.score(1000)
            return procgame.game.SwitchContinue

VP:

* Create 2 switches by the table outlanes. Name them `sw21` and `sw22`
* Open the exported VP_Switch.txt and copy the outlane subs. (you will already have these subs if followed above)

        ' outlaneL hit 
        Sub sw21_Hit():Controller.Switch(21) = 1 :End Sub
        Sub sw21_UnHit():Controller.Switch(21) = 0 :End Sub
        ' outlaneR hit 
        Sub sw22_Hit():Controller.Switch(22) = 1 :End Sub
        Sub sw22_UnHit():Controller.Switch(22) = 0 :End Sub

* Put these into VPs script

Run game and hit the outlanes to score 1000

---

### Add ball save + Lamp

SGM:
* View > Machine > Switches
* Rename `shooter_lane` to `shooterLane`
* View > Machine > Lamps
* Check you have a lamp with a tag named `shoot_again`. `L12`

PROC:

* Add a `starting_ball` variable to the `BaseGameMode.py` under the super method.

        super(BaseGameMode, self).__init__(game=game, priority=5, mode_type=AdvancedMode.Game)
        self.starting_ball = False

* Set the `starting_ball` to `True` in the `evt_ball_starting` handler

        def evt_ball_starting(self):
            """ an event that gets fired when a ball is starting (for any player) """

            # since we might actually want to account for time spent in the trough,
            # let's reset the timer when the shooter lane goes inactive.
            self.game.sound.fadeout_music()
            self.game.sound.play_music('base-music-bgm')
            self.starting_ball = True   

* Create a switch handler for the `shooter` when inactive to start the ball save.

        def sw_shooterLane_inactive_for_250ms(self, sw):
            if self.starting_ball:
                self.starting_ball = False
                self.game.enable_ball_saver(num_balls_to_save=1, allow_multiple_saves=True)            
            return procgame.game.SwitchContinue

VP:
* Add a new light and place near flippers
* Rename to L12
* Add 12 to the lights timer interval box
* Add to collection `AllLamps`. Right click lamp and `add to collection`.
* Save and Run

----

### Add Target

SGM:
* View > Machine > Switches
* Name S23 as `target1`
* Set the dropdown type to `PulseSw`
* Save
* Export > Visual Pinball > Switches

PROC:
* Create a switch handler for `target1` when active

        def sw_target1_active(self, sw):
            self.game.score(1000)           
            self.game.displayText("Target Hit " + str(1000))
            return procgame.game.SwitchContinue

VP:
* Create a new target object. (place where you can hit)
* Name it `sw23` and set  the type to `HitTargetRound`
* Copy the subroutine from the VP switch export. `VP_switch.txt` and paste into the table script.

        ' target1 hit 
        Sub sw23_Hit():vpmTimer.PulseSw 23:End Sub

----

### Add Spinner

SGM:
* View > Machine > Switches
* Name S24 as `spinner1`
* Set the dropdown type to `Spinner`
* Save
* Export > Visual Pinball > Switches

PROC:
* Create a switch handler for `spinner1` when active

        def sw_spinner1_active(self, sw):
            self.game.score(50)           
            self.game.sound.play('service_next')
            return procgame.game.SwitchContinue

VP:
* Create a new spinner object. (place where you can hit)
* Name it `sw24`
* Copy the subroutine from the VP switch export. `VP_switch.txt` and paste into the table script.

        ' spinner hit 
        Sub sw24_Spin():vpmTimer.PulseSw 24:End Sub

----

### Add Saucer

SGM:
* View > Machine > Switches
* Name switch `S25` as `saucer1`
* Set the dropdown type to `Saucer`
* View > Machine > Coils
* Name coil `C01` as `saucer1`
* Check to do a ball search from this kicker
* Save
* Export > Visual Pinball > Full script

PROC:
* Create a switch handler for `saucer1` when active. And when active for 2 seconds kick out.

        def sw_saucer1_active(self, sw):
            self.game.score(1500)
            return procgame.game.SwitchContinue

        def sw_saucer1_active_for_2s(self, sw):
            self.game.score(1500)
            self.game.coils.saucer1.pulse()
            return procgame.game.SwitchContinue

VP:
* Create a new kicker object.
* Set the display to `KickerCup`
* Name it `sw25`
* Add `bssaucer1` to global variables. 

        `Dim bsTrough, bssaucer1`
* Copy ball stack routine from the `VP_ScriptFull.txt` and paste into the table script under the `bsTrough`

        Set bssaucer1=New cvpmBallStack : With bssaucer1
        .InitSaucer sw25, 25, 80, 5
        .initSounds "Solenoid", "Solenoid", "Solenoid"
        .CreateEvents "bssaucer1", sw25
        End With

* Add a callback

        SolCallback(1) = "bssaucer1.SolOut"

----

### Add Bumpers

> Bumpers in VP auto fire, so not much need to add coils

SGM:
* View > Machine > Switches
* Name S26 as `bumper1`
* Set the dropdown type to `PulseSw`
* Save
* Export > Visual Pinball > Switches

PROC:
* Create a switch handler for `bumper1` when active

        def sw_bumper1_active(self, sw):
            self.game.score(500)           
            self.game.displayText("Bumper Hit " + str(500))
            return procgame.game.SwitchContinue

VP:
* Create a new bumper object.
* Name it `sw26`
* Copy the subroutine from the VP switch export. `VP_switch.txt` and paste into the table script.

        ' target1 hit 
        Sub sw26_Hit():vpmTimer.PulseSw 26:End Sub

----

### Add Slings

> Slings in VP auto fire, so not much need to add coils unless want to

SGM:
* View > Machine > Switches
* Should be switches for slings `slingL` `slingR`
* Set the dropdown type to `PulseSw`
* Save

PROC:
* Create a switch handlers for `slingL` and `slingR` when active

        def sw_slingL_active(self, sw):
            self.game.score(50)           
            self.game.displayText("Sling L " + str(50))
            return procgame.game.SwitchContinue

        def sw_slingR_active(self, sw):
            self.game.score(50)           
            self.game.displayText("Sling R " + str(50))
            return procgame.game.SwitchContinue

VP:
* Update the existing handlers in script. Search for `RightSlingShot_Slingshot` and `LeftSlingShot_Slingshot`
* Change the `vpmTimer.PulseSw 51` to match the switches number
