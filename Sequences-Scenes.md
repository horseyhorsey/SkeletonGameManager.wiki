### Sequences / Attract
----------

See [Skeleton Game MarkUp Language](http://skeletongame.com/sg-display-markup-language/) for information about all layers and Markup.

[Attract](https://github.com/horseyhorsey/SkeletonGameManager/wiki/Attract), [Sequences](https://github.com/horseyhorsey/SkeletonGameManager/wiki/Sequences)


This view is a way of viewing and editing the Attract.yaml entries.

From the dropdown you can select between the Attract.yaml and another saved Sequences.yaml. Attract and Sequences are the same, only the Attract is used for the AttactMode.

Create new scene by selecting the type and plus button to add. You can duplicate a scene layer with the pin icon.

![text](img/seq_attractmain.jpg)

Each scene has the copy button (on the right of the grid). This shows you a window of the YamlStruct it takes to build the selected layer. You can copy this and use it as a dictionary to use in Python code behind. Then you can generate a layer of that "Style" in game:

![text](img/seq_yaml.jpg)

#### Pyprocgame Example

The following is an example of just a TextLayer struct copied from SGM, then using the dmdHelper to create the layer:

	yaml = {"text_layer": {"x": "0", "y": "0", "v_justify": "top", "h_justify": "left", "Text": "TEXT LAYER", "Font": "default", "FontStyle": "default", "duration": 3.0}}
	new_layer = self.game.dmdHelper.generateLayerFromYaml(yaml)

Any layer creation like this is fine, but with a single text layer I'd approach differently sometimes, especially when would like it to be dynamic in the mode. Remove the text_layer object name and instead use **generateTextLayerFromYaml**

	yaml = {"x": "0", "y": "0", "v_justify": "top", "h_justify": "left", "Text": "TEXT LAYER", "Font": "default", "FontStyle": "default", "duration": 3.0}
	new_text_layer = self.game.dmdHelper.generateTextLayerFromYaml(yaml)

	# Set the text from layer created
	new_text_layer.set_text("Yo Pin Munchers", force_update=True)



Both of these examples save you writing less code behind for layers.



