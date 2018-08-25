----------
### Animations
----------

![text](img/asset_animations.jpg)

#### Tool bar
----------

**Folder** = Opens the Assets/Dmd directory

----------
#### Usage
----------

Drag drop Images, Video to the Available Animations list. This will copy the file to the dmd directory.

Drop / Drop your available files to the asset list.

#### Anim file options
----------

**Key** = The key you want to use as a reference. Haven't tested, but with the audio assets multiple keys can be specified for one file. When accessed it pulls random file with the key back.

**File** = The file name. Can be prefixed with sub directories, see **explosion1_64x48**.

**Scale** = Scale up or down.

**XLoc** = Starting X location of the anim

**YLoc** = Starting Y location of the anim

**Frame** = 1 is default. 2 will speed up the frames

**Repeat** = Repeats / Loops animation 

**Hold** = Hold the last frame when animation finished?

**Comp** = composite_op. Removes color mapping from Image/Video. **'blacksrc', 'magentasrc', 'greensrc'**

**SMov** = Used for video files to set Streaming mode to True

**SPng** = Same as SMov but for png, images

**SPngC** = Same as SPng but is cached

**Skip** = Makes the AssetManager skip this file when loading. You can access this asset by using:
	
	self.animLayer1 = self.game.load_skipped_asset('MySkippedAnimation')

----------
#### SkeletonGame Usage Reference
----------

You can access these keys from SkeletonGame.

		missing_anim = self.game.animations['missing']
		self.layer = missing_anim        

*There are helpers throughout the framework that will accept the keys.*