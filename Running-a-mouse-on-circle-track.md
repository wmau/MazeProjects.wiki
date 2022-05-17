# Set up
## Priming all water ports
1. On the 9th floor water maze room's computer, open `lick_dispense.ino`.
2. Water evaporates from the apparatus overnight so we need to bring the water level back out. Set `pumpOpen` to some value around 4000. 
3. Upload `lick_dispense.ino` and touch all the ports until water comes out of each port. 
4. Change `pumpOpen` to your desired experimental output amount (~30-60) and touch each port again so that each port has a drop of water on it. 

## Setting up circle track configurations
1. Open `circle_track_lick.ino`. 
2. Set the `rewarded` ports and the experiment `duration` (30 min or 1800000 ms).
3. Upload `circle_track_lick.ino`. 

## Setting up Miniscope acquisition software]
1. Attach the Miniscope to the the mouse.
2. Open Miniscope Acquisition software with the appropriate configuration file. 
3. Toggle external trigger on. The LED will switch off. Turn it back on by using the LED power slider manually. External trigger takes 2 frames for the LED to actually turn on by default, so we'll just leave it on to not have to deal with that. 

## Beginning the experiment
1. Open PyCharm. 
2. Place the mouse on the track facing the clockwise direction at the 12 o'clock position. 
2. To trigger both the circle track and the recordings, run the following: 
```
from LickArduino import read_Arduino
read_Arduino()
```

## After the experiment
1. Detach the Miniscope from the mouse. 
2. The lick files are saved in `r'F:\Data\Will\Test'` by default. Transfer the lick file and the Miniscope/behavioral recordings to `csstorage`.