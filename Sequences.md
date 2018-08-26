### Sequences.yaml

This file keeps all saved layers and can be used in game. These are kept in a game dictionary under **generated_sequences** 


----------


Exactly the same as an Attract.yaml but with names like the following, **ScoreLayerBackground**

	Sequence:
		- group_layer:
    		Name: ScoreLayerBackground
    		contents:
    			- animation_layer:        			
        			name: castle_wall
			        zoom_layer:
			          frames_per_zoom: 1
			          total_zooms: 30
			          scale_start: 0.1
			          scale_stop: 1.0
			        rotate_layer: {}
			        move_layer:
			          frames: 15
			          target_x: 0
			          target_y: 0
			          start_x: 0
			          start_y: 0
			          trans_length: 15
			        fade:
			          param: 'off'
			          frame_count: 25

#### Game usage

Advanced mode has a method **play_sequence** which puts plays the sequence on that calling modes layer.

Another method **get_sequence(self, key)** which will pull back that layer from the **self.game.generated_sequences**

#### play_sequence

##### Play sequence standard scene:

	self.play_sequence('ScoreLayerBackground')


##### Play sequence method with optional overlaytext:

	self.play_sequence('ScoreLayerBackground', True, True, ["PLAYER", "SCORES", "69,000,000], 'default', 'greenstyle')

##### get_sequence
		
		# Get a saved sequence and overlay mode text when player collects

		# This is a text layer for the mode
        self.pinball_text_layer.set_text("Pinball: {} Collected".format(letter), force_update=True)

		# Retrieve the actual layer from getting the sequence into the modes layer
        self.layer = self.get_sequence('SpecialMovingJumpingPinballGroup').layer

		# Append text layer on top of the modes layer
        self.layer.layers.append(self.pinball_text_layer)



![text](img/seq_sequencesfull.jpg)