  * `RR.data[mouse][session].assemblies` is a dictionary with 6 entries that describes the detected ensembles. 
    * `RR.data[mouse][session].assemblies['patterns']` is a (ensemble, neuron) array of how much each neuron contributes to each ensemble (its weight). 
    * `RR.data[mouse][session].assemblies['significance']` is a `PCA` instance (from sklearn) that is not often accessed.
    * `RR.data[mouse][session].assemblies['z_data']` is a (neuron, time) array of normalized activity (within neuron). 
    * `RR.data[mouse][session].assemblies['orig_data']` is a (neuron, time) array of the original input data (smoothed, binarized S).   
    * `RR.data[mouse][session].assemblies['activations']` is a (ensemble, time) array of activation strengths for each ensemble.  
    * `RR.data[mouse][session].assemblies['fields']` is a `PlaceFields` [instance](https://github.com/wmau/CaImaging/blob/master/CaImaging/PlaceFields.py#L16) computed from `...['activations']`. 