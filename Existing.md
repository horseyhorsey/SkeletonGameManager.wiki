## Opening Existing Games

### File Menu > Open
	
Select a compatible SkeletonGame folder.

For a game to load into the UI successfully it relies on you having the standard configuration files that come with all SkeletonGame default Examples.

##### Example Game Folder

	GameFolder
		- config
			- asset_list.yaml
			- attract.yaml
			- machine.yaml
			- new_score_display.yaml
		config.yaml

[EmptyGame Code Example](https://github.com/horseyhorsey/PyProcGameHD-SkeletonGame/tree/dev/EmptyGame)

##### ** Machine.yaml

If your machine.yaml is a Dictionary (by default) then it will ask you to convert to list type and  will back up your existing Machine configuration file.