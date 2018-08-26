Trophy's are enabled in GameConfig > Default Modes > Trophys

*Note: These rely on the Profiles being enabled.* 

## Profiles ##

A basic menu is provided to create new players when starting a game.

Each player profile is saved in a profiles directory.

The template for a player profile is **config/profiles_default.yaml**.

For me most of the time this is very similar to the games audits but with added keys.

## Trophys ##

The template for Trophy Data **config/trophy\_default\_data.yaml**

Each player trophy file is saved in a trophys directory under the profile (player's) name.

They can be used in game like so. Trophy has a mode which displays the trophy above your other layers in game.

	total_time = (plr_data['Audits']['Total Game Time'] + ball_time_seconds)

	# In Ball 1 and Trophys are enabled    ?
    if self.ball == 1 and self.use_player_trophys:

		# Show 10 minutes played ??
        if not self.trophy_mode.is_trophy_complete('Played for 10 Minutes'):
            if (total_time > (10 * 60)):
				# Display the trophy in the TrophyMode
                self.trophy_mode.set_and_display_trophy_completed('Played for 10 Minutes')

		# Show 60 minutes played ??
        elif not self.trophy_mode.is_trophy_complete('Played for 1 Hour'):
            if (total_time > (60 * 60)):
                self.trophy_mode.set_and_display_trophy_completed('Played for 1 Hour')

The view is a quicker way to add trophys to the game.


![text](img/trophy.jpg)