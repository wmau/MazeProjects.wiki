`RR` refers to an instance of the `RecentReversal` class. 

`RR.data` is a dictionary that contains the data separated by each mouse. 
* Each entry in `RR.data[mouse]` is a dictionary that contains data separated by session. 
* * Each entry in `RR.data[mouse][session]` is a `CalciumSession` [instance](https://github.com/wmau/MazeProjects/blob/master/CircleTrack/MiniscopeFunctions.py#L35) 

`RR.meta` is a dictionary that has useful lists for session and mouse names. 

`RR.save_configs` is a dictionary that has useful metadata for saving figures. 
