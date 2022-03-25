`RR` refers to an instance of the `RecentReversal` class. 

`RR.data` is a dictionary that contains the data separated by each mouse. 
Each entry in `RR.data[mouse]` is a dictionary that contains data separated by session. 
* Each entry in `RR.data[mouse][session]` is a `CalciumSession` [instance](https://github.com/wmau/MazeProjects/blob/master/CircleTrack/MiniscopeFunctions.py#L35) 
  * `RR.data[mouse][session].assemblies` is a dictionary with 6 entries. 
    * `RR.data[mouse][session].assemblies['patterns']` is a (ensemble, neuron) array of how much each neuron contributes to each ensemble (its weight). 
    * `RR.data[mouse][session].assemblies['significance']` is a `PCA` object (from sklearn) that is not often accessed.
    * `RR.data[mouse][session].assemblies['z_data']` is a (neuron, time) array of normalized activity (within neuron). 
    * `RR.data[mouse][session].assemblies['orig_data']` is a (neuron, time) array of the original input data (smoothed, binarized S).   
    * `RR.data[mouse][session].assemblies['activations']` is a (ensemble, time) array of activation strengths for each ensemble.  

`RR.meta` is a dictionary that has useful lists for session and mouse names. 

`RR.save_configs` is a dictionary that has useful metadata for saving figures. 
