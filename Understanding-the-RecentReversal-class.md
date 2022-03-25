`RR` refers to an instance of the `RecentReversal` class. 

`RR.data` is a dictionary that contains the data separated by each mouse. 
Each entry in `RR.data[mouse]` is a dictionary that contains data separated by session. 
* Each entry in `RR.data[mouse][session]` is a `CalciumSession` [instance](https://github.com/wmau/MazeProjects/blob/master/CircleTrack/MiniscopeFunctions.py#L35) with 5 attributes. 
  * `RR.data[mouse][session].assemblies` is a dictionary with 6 entries that describes the detected ensembles. 
    * `RR.data[mouse][session].assemblies['patterns']` is a (ensemble, neuron) array of how much each neuron contributes to each ensemble (its weight). 
    * `RR.data[mouse][session].assemblies['significance']` is a `PCA` instance (from sklearn) that is not often accessed.
    * `RR.data[mouse][session].assemblies['z_data']` is a (neuron, time) array of normalized activity (within neuron). 
    * `RR.data[mouse][session].assemblies['orig_data']` is a (neuron, time) array of the original input data (smoothed, binarized S).   
    * `RR.data[mouse][session].assemblies['activations']` is a (ensemble, time) array of activation strengths for each ensemble.  
    * `RR.data[mouse][session].assemblies['fields']` is a `PlaceFields` [instance](https://github.com/wmau/CaImaging/blob/master/CaImaging/PlaceFields.py#L16) computed from `...['activations']`. 
  * `RR.data[mouse][session].behavior` is a `BehaviorSession` [instance](https://github.com/wmau/MazeProjects/blob/master/CircleTrack/BehaviorFunctions.py#L1061) with 3 attributes. 
    * `RR.data[mouse][session].behavior.data` is a dictionary with many entries, usually with intuitive keys. I'll document the most important/non-intuitive ones. 
      * `RR.data[mouse][session].behavior.data['df'] is your master DataFrame with several columns, each row corresponding to a frame. 
        * x,y = position in space.
        * frame = frame number. 
        * distance = distance moved since last frame.
        * water = boolean indicating whether water was delivered on this frame.
        * lick_port = which port was licked (-1 if no ports are being licked). 
        * lin_position = position in polar coordinates (0 - 2pi). 
        * trials = trial (lap) number the mouse is currently on.
        * t = time in ms. 
      * `RR.data[mouse][session].behavior.data['ports']` and `...['lin_ports']` are the approximate locations of the reward ports (identified by the position of the mouse when it licks) in xy space and polar space. 
      * `RR.data[mouse][session].behavior.data['all_licks']` is a (trial, port) array of number of licks at each port on each trial. 
      * `RR.data[mouse][session].behavior.data['learning']` is deprecated, but info can be found [here](https://github.com/wmau/MazeProjects/blob/b2f77f2e648c02bd7093436259c4fbe7f7d842a8/CircleTrack/BehaviorFunctions.py#L1396).
    * `RR.data[mouse][session].behavior.meta` is not commonly accessed.
    * `RR.data[mouse][session].behavior.sdt` is the output from this [function](https://github.com/wmau/MazeProjects/blob/b2f77f2e648c02bd7093436259c4fbe7f7d842a8/CircleTrack/BehaviorFunctions.py#L1325).
  * `RR.data[mouse][session].imaging is a dictionary with intuitive keys if you understand Minian outputs. 
    * `RR.data[mouse][session].imaging['spike_times']` is a neuron-length list of arrays that contain the frame numbers where there was a above-threshold S value. `...['spike_mags']` contains the magnitudes of these spikes. 
  * `RR.data[mouse][session].meta` contains lots of metadata about the session. 
    * `RR.data[mouse][session].meta['folder']` is the directory of the session. 
    * `RR.data[mouse][session].meta['spatial_bin_size']` is the spatial bin size of all analyses in radians (corresponds roughly to 2 cm in our environment). 
    * `RR.data[mouse][session].meta['S_std_thresh']` is deprecated. 
    * `RR.data[mouse][session].meta['threshold']` is the velocity threshold that was passed when computing `PlaceFields`, in cm/s. 
    * `RR.data[mouse][session].meta['local']` is a boolean that indicates whether it loaded data in from csstorage (False) or locally from my machine (True). 
    * `RR.data[mouse][session].meta['paths']` is a dictionary that contains useful file paths. 
  * `RR.data[mouse][session].spatial` is a `PlaceFields` [instance](https://github.com/wmau/CaImaging/blob/master/CaImaging/PlaceFields.py#L16), computed from the (neuron, time) S matrix. 


`RR.meta` is a dictionary that has useful lists for session and mouse names. 

`RR.save_configs` is a dictionary that has useful metadata for saving figures. 
