## Music, Voice, Sfx
----------

#### Usage
----------

Drag drop audio files to the current audio asset type.

Drag / Drop from the available files into the DataGrid on the right to add them to the asset list.

#### Tool bar

**Folder** = Open the Audio 
directory

![text](img/asset_music.jpg)

![text](img/asset_sfx.jpg)

----------
#### SkeletonGame Usage Reference
----------

Audio can be played inside SkeletonGame with these keys

	self.game.sound.play('ball_saved')
	self.game.sound.play('ball_saved', channel=2)
	self.game.sound.stop('ball_saved')
	self.game.sound.play_music('base-music-bgm')
	self.game.sound.stop_music('base-music-bgm')

