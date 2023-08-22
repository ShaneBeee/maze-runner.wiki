Here is a simple example of making a maze.

```vb
command /maze <size:number=5>:
	trigger:
		# load some structures
		# In this scenario our structures are 2x2 in size
		set {_room} to structure named "room"
		set {_chest} to structure named "room_chest"
		set {_wall} to structure named "wall"

		# create our new maze
		set {_maze} to new maze with size {_size}
		set {_loc} to location of target block

		# loop all the cells so we can place our structures
		loop cells of {_maze}:
			# We offset our location based on the cell
			# our structure is 2x2 so we multiply the offset
			set {_l} to {_loc} ~ (cell offset of loop-cell ** vector(2,0,2))

			# place our wall
			if cell type of loop-cell = wall:
				place structure {_wall} at {_l}

			# place our passages (this is not on the escape route so we'll maybe put some chests)
			else if cell type of loop-cell = passage:
				chance of 3%:
					place structure {_chest} at {_l}
				else:
					place structure {_room} at {_l}

			# place empty rooms along the escape route (no chests)
			else:
				place structure {_room} at {_l}
```

How it looks when running `/maze 15`
![](https://i.imgur.com/HnIpEJv.png)