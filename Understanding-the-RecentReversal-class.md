# Overview
`RR` refers to an instance of the `RecentReversal` class. 

`RR.data` is a dictionary that contains the data separated by each mouse and each entry in `RR.data[mouse]` is a dictionary that contains data separated by session: each entry in `RR.data[mouse][session]` is a `CalciumSession` [instance](https://github.com/wmau/MazeProjects/blob/master/CircleTrack/MiniscopeFunctions.py#L35) with 5 attributes. 

In short, the `RR` instance looks like this:
```
RR.data 
|-- mouse1
|   |-- session1
|   |   |-- RR.data[mouse1][session1].assemblies
|   |   |-- RR.data[mouse1][session1].behavior
|   |   |-- RR.data[mouse1][session1].imaging
|   |   |-- RR.data[mouse1][session1].meta
|   |   |-- RR.data[mouse1][session1].spatial
|   |-- session2
|   |-- sessionN
|-- mouse2
|   |-- session1
|   |-- session2
|   |-- sessionN
|-- mouseN
|   |-- session1
|   |-- session2
|   |-- sessionN
```
# Ensembles (legacy name was "assemblies")
`RR.data[mouse][session].assemblies` is a dictionary with 6 entries that describes the detected ensembles. 
* `RR.data[mouse][session].assemblies['patterns']` is a `(ensemble, neuron)` array of how much each neuron contributes to each ensemble (its weight). 
* `RR.data[mouse][session].assemblies['significance']` is a `PCA` instance (from `sklearn`) that is not often accessed.
* `RR.data[mouse][session].assemblies['z_data']` is a `(neuron, time)` array of normalized activity (within neuron). 
* `RR.data[mouse][session].assemblies['orig_data']` is a `(neuron, time)` array of the original input data (smoothed, binarized S).   
* `RR.data[mouse][session].assemblies['activations']` is a `(ensemble, time)` array of activation strengths for each ensemble.  
* `RR.data[mouse][session].assemblies['fields']` is a `PlaceFields` [instance](https://github.com/wmau/CaImaging/blob/master/CaImaging/PlaceFields.py#L16) computed from `...['activations']`. 

# Behavior
`RR.data[mouse][session].behavior` is a `BehaviorSession` [instance](https://github.com/wmau/MazeProjects/blob/master/CircleTrack/BehaviorFunctions.py#L1061) with 3 attributes. 
* `RR.data[mouse][session].behavior.data` is a dictionary with many entries, usually with intuitive keys. I'll document the most important/non-intuitive ones. 
  * `RR.data[mouse][session].behavior.data['df']` is your master DataFrame with several columns, each row corresponding to a frame. 
    * x,y = position in space.
    * frame = frame number. 
    * distance = distance moved since last frame.
    * water = boolean indicating whether water was delivered on this frame.
    * lick_port = which port was licked (-1 if no ports are being licked). 
    * lin_position = position in polar coordinates (0 - 2pi). 
    * trials = trial (lap) number the mouse is currently on.
    * t = time in ms. 
* `RR.data[mouse][session].behavior.data['ports']` and `...['lin_ports']` are the approximate locations of the reward ports (identified by the position of the mouse when it licks) in xy space and polar space. 
* `RR.data[mouse][session].behavior.data['all_licks']` is a `(trial, port)` array of number of licks at each port on each trial. 
* `RR.data[mouse][session].behavior.data['learning']` is deprecated, but info can be found [here](https://github.com/wmau/MazeProjects/blob/b2f77f2e648c02bd7093436259c4fbe7f7d842a8/CircleTrack/BehaviorFunctions.py#L1396).
* `RR.data[mouse][session].behavior.meta` is not commonly accessed.
* `RR.data[mouse][session].behavior.sdt` is the output from this [function](https://github.com/wmau/MazeProjects/blob/b2f77f2e648c02bd7093436259c4fbe7f7d842a8/CircleTrack/BehaviorFunctions.py#L1325).

# Imaging
`RR.data[mouse][session].imaging` is a dictionary with intuitive keys if you understand Minian outputs. 
* `RR.data[mouse][session].imaging['spike_times']` is a neuron-length list of arrays that contain the frame numbers where there was a above-threshold S value. `...['spike_mags']` contains the magnitudes of these spikes. 
* `RR.data[mouse][session].meta` contains lots of metadata about the session. 
  * `RR.data[mouse][session].meta['folder']` is the directory of the session. 
  * `RR.data[mouse][session].meta['spatial_bin_size']` is the spatial bin size of all analyses in radians (corresponds roughly to 2 cm in our environment). 
  * `RR.data[mouse][session].meta['S_std_thresh']` is deprecated. 
  * `RR.data[mouse][session].meta['threshold']` is the velocity threshold that was passed when computing `PlaceFields`, in cm/s. 
  * `RR.data[mouse][session].meta['local']` is a boolean that indicates whether it loaded data in from csstorage (False) or locally from my machine (True). 
  * `RR.data[mouse][session].meta['paths']` is a dictionary that contains useful file paths. 

# Spatial fields
`RR.data[mouse][session].spatial` is a `PlaceFields` [instance](https://github.com/wmau/CaImaging/blob/master/CaImaging/PlaceFields.py#L16), computed from the `(neuron, time)` S matrix. 
* `RR.data[mouse][session].spatial.data` contains actual data about behavior and neural activity. 
  * `RR.data[mouse][session].spatial.data['t']` is the timestamp in milliseconds.
  * `RR.data[mouse][session].spatial.data['x']` is the position of the mouse in polar coordinates (radians). 
  * `RR.data[mouse][session].spatial.data['y']` is a dummy array of 0s since the linearized data is 1-D. 
  * `RR.data[mouse][session].spatial.data['neural']` is the `(neuron, time)` matrix (usually S) that place fields will be extracted from. 
  * `RR.data[mouse][session].spatial.data['velocity']` is the velocity of the mouse in cm/s.
  * `RR.data[mouse][session].spatial.data['running']` is a boolean array that is `True` when the mouse is running above the velocity threshold. Only these periods are analyzed for place fields. 
  * `RR.data[mouse][session].spatial.data['occupany_map']` is a `(# spatial bins,)` array that contains the number of frames where the mouse is running inside that spatial bin. 
  * `RR.data[mouse][session].spatial.data['placefields']` is `(neuron, spatial bin)` array that describes the 1D histogram of calcium activity, binned in space, and weighted by `S` intensity. This data is NOT normalized by occupancy. 
  * `RR.data[mouse][session].spatial.data['placefields_normalized']` is the same as the above, but normalized (divided by) the occupancy map. 
  * `RR.data[mouse][session].spatial.data['spatial_info']` is a list of spatial information in bits/spike. I typically do not use this measure for the reasons discussed here: https://pubmed.ncbi.nlm.nih.gov/29432886/. 
  * `RR.data[mouse][session].spatial.data['spatial_info_z']` is the measure I use instead, which is the spatial information z-scored relative to a distribution of spatial information computed from 500 shuffles. In short, I shift the calcium activity time series by a random amount each shuffle, then compute the spatial information. I do this 500 times to make the surrogate distribution. 
  * `RR.data[mouse][session].spatial.data['spatial_info_pvals']` is an array of p-values describing the statistical significance of the real spatial information compared to the surrogate (likelihood of having this high spatial information compared to chance). 
  * `RR.data[mouse][session].spatial.data['placefield_centers']` is basically the `np.argmax` of `placefields_normalized`. 
  * `RR.data[mouse][session].spatial.data['trial_occupancy']` is a `(trial, spatial bin)` array, basically like `occupancy_map`, but split into trials. 
  * `RR.data[mouse][session].spatial.data['rasters']` is a `(neuron, trial, spatial bin)` array that describes the spatial activity per trial extracted from binarized `S`. This is NOT normalized by `trial_occupancy`. 
  * `RR.data[mouse][session].spatial.data['place_cells']` is an array that contains the index of every cell that met statistical criteria to be classified as a place cell. The default criteria are: 
    * At least 25 calcium transients in its raster.
    * Spatial information p-value < 0.001. 
* `RR.data[mouse][session].spatial.meta` contains information about the data that went into `PlaceFields`. 
  * `RR.data[mouse][session].spatial.meta['circular']` is a boolean indicating whether the position data was linearized into polar coordinates. 
  * `RR.data[mouse][session].spatial.meta['bin_size']` is the spatial bin size in radians. The default is 0.05, which corresponds roughly to 2 cm. This value is inherited from `RR.data[mouse][session].meta['spatial_bin_size']`. 
  * `RR.data[mouse][session].spatial.meta['velocity_threshold']` is in cm/s. Velocity above this value means the data at that timestamp will be considered for place field analysis. This value is inherited from `RR.data[mouse][session].meta['threshold']`. 
  * `RR.data[mouse][session].spatial.meta['place_cell_pval']` is the p-value threshold for a cell to be considered a place cell. 
  * `RR.data[mouse][session].spatial.meta['place_cell_transient_threshold']` is the minimum number of transients during running to be in consideration for place cell status. 


# Metadata 
`RR.data[mouse][session].meta` is a dictionary that contains metadata about certain preprocessing steps and also directories where data lives. 
* `RR.data[mouse][session].meta['folder']` is the path to the original dataset on csstorage. 
* `RR.data[mouse][session].meta['spatial_bin_size']` is the spatial bin size in radians that gets fed into `PlaceFields`. 
* `RR.data[mouse][session].meta['S_std_thresh']` is deprecated. 
* `RR.data[mouse][session].meta['threshold']` is the speed threshold for `PlaceField` in cm/s. 
* `RR.data[mouse][session].meta['local']` is a boolean. That's it. Just kidding. This is complicated. When it's `True`, it converts the path in `RR.data[mouse][session].meta['folder']` into the local equivalent. This means that it assumes you have preprocessed `CalciumSession` data on a local drive. By default, this is `D:\Projects` from this [function](https://github.com/wmau/MazeProjects/blob/9103e2d0ab1fad659b10d4a9d6e76d914258f0b2/CircleTrack/utils.py#L895). This means that you have run `CalciumSession` on that session already and saved a bunch of `pkl` files on a local drive. If the input argument `local` is `True`, `CalciumSession` will search for `pkl` files corresponding to `imaging`, `behavior`, etc. in the local equivalent. It assumes the local equivalent has the same directory structure as csstorage. If it doesn't find those `pkl` files, it'll just compute everything again and save them in that directory. 

`RR.save_configs` is a dictionary that has useful metadata for saving figures. 
