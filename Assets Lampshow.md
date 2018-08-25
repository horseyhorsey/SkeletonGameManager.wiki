### Lampshows / RGB Shows
----------

![text](img/asset_lamps.jpg)

----------

#### Tool bar

**Folder** = Open the lampshow 
directory

**Reverse** = Reverses a lampshow / rgbshow


----------
#### Usage
----------

Drag drop lampshow or Rgbshow to the Available show files list. This will copy the show to the lampshow directory.

Drag / Drop from the available shows into the the DataGrid on the right to add them to the asset list.

----------
#### SkeletonGame Usage Reference
----------

The lampshow key can be invoked with the default Lamp Controller in procgame.

	self.game.lampctrl.play_show('FlashShow1')
	self.game.lampctrl.stop_show('FlashShow1')

RgbShows:

	self.game.rgbshow_player.play_show("MyRgbShow")
	self.game.rgbshow_player.stop("MyRgbShow")
