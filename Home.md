Welcome to the SMARTS wiki!

Understanding the competition track:

## Set up 
Welp! The setup stuff finally worked, so I can now focus on actually understanding the competition `track1`. 

First off, the action space is **discrete** and has 4 actions available:

```
        0: [0, 0],  # slow_down
        1: [dist, 0],  # keep_direction
        2: [dist, angle],  # turn_left
        3: [dist, -angle],  # turn_right
```

The angle of the turn is always `$\pi/6` and the `dist` is calculated from the current speed using a time delta.



