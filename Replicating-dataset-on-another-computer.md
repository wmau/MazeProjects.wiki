# Instructions
You can start from any of the sections listed here, with later sections corresponding to progressively more and more processed data. Some of these involve manual correction, so there is significant time savings with each section. To fully replicate the dataset as of June 10, 2022 on a drive separate from `csstorage`, you will need to follow these instructions and perform each step for each session and each mouse. 

# Setup.
1. Clone the following repositories: 

https://github.com/wmau/MazeProjects (this one)

https://github.com/wmau/CaImaging

https://github.com/wmau/memory_flexibility (private)

2. Replicate the environment. MazeProjects should have an updated `environment.yml`. 
3. Set up a PyCharm project or somehow `sys.path.extend()` the paths of all of these repositories in order for imports to work. 

# From raw-ish data.
Start here if you want to reproduce the dataset from ezTrack outputs + Minian + CellReg outputs. Links to `CaImaging.CellReg` functions that produce the `SpatialFootprints` folder: [CellRegObj](https://github.com/wmau/CaImaging/blob/master/CaImaging/CellReg.py#L84) and [SpatialFootprints](https://github.com/wmau/CaImaging/blob/master/CaImaging/CellReg.py#L15). The folder structure should look like this for each animal: 
```
mouse_folder
|-- YYYY_MM_DD_Goals1
|   |-- HH_MM_SS
|   |   |-- BehavCam0
|   |   |   |-- Merged.avi (merged behavior movie)
|   |   |   |-- Merged*_LocationOutput.csv (DLC or ezTrack output)
|   |   |   |-- timeStamps.csv (timestamps from Miniscope Acquisition software)
|   |   |-- Miniscope
|   |   |   |-- minian (Minian output)
|   |   |   |-- timeStamps.csv (timestamps from Miniscope Acquisition software)
|   |   |-- H[0-9]{2}_M[0-9]{2}_S[0-9]{2}.[0-9]{4} [0-9]{4}.txt (lick timestamps)
|-- YYYY_MM_DD_Goals2
|-- YYYY_MM_DD_Goals3
|-- YYYY_MM_DD_Goals4
|-- YYYY_MM_DD_Reversal
|-- Spatial Footprints
|   |-- CellRegResults (CellReg refers to the Matlab script)
|   |   |-- aligned_data_struct.mat (CellReg output)
|   |   |-- CellRegCentroids.pkl (CellRegObj output)
|   |   |-- CellRegFootprints.pkl (CellRegObj output)
|   |   |-- cellRegistered_YYYYMMDD_HHMMSS.mat (CellReg output)
|   |   |-- CellRegResults.csv (CellRegObj output)
|   |   |-- modeled_data_struct.mat (CellReg output).
|   |-- YYYY_MM_DD_Goals1.mat (SpatialFootprints output)
|   |-- YYYY_MM_DD_Goals2.mat 
|   |-- YYYY_MM_DD_Goals3.mat 
|   |-- YYYY_MM_DD_Goals4.mat 
|   |-- YYYY_MM_DD_Reversal.mat 

```

4. Run below:
```
from CircleTrack.BehaviorFunctions import Preprocess
P = Preprocess(session_folder)
```
5. STOP here if `P.meta["folder"]` is anything in `csstorage/Will` or you risk overwriting my data. Otherwise, run `P.find_outliers()` to find mistracks if you want. Or assume they are accurate. 
6. `P.final_save()`. This saves a `csv` called `PreprocessedBehavior.csv` in the session folder and also `metadata.pkl`. `metadata.pkl` is safe to delete whenever you like since the lowest level functions will call the function that produces it if it is missing. If you are running into `FileNotFound` errors, deleting this file may fix them. 

# From manually corrected behavior data. 
Start here if you want to reproduce the dataset after manually corrected behavior data (`PreprocessedBehavior.csv`). Starting from here will significantly reduce the time you spend manually correcting behavior mistracks. 

7. Run below:
```
from CircleTrack.MiniscopeFunctions import CalciumSession
C = CalciumSession(session_folder, local=False)
```

This should take a few minutes per session for it to run permutation tests to do place cell significance detection. After that, it will save the following files to the session folder on `csstorage`: 

```
Assemblies.pkl
PlaceFields.pkl
PlaceFieldTrials.pkl
SyncedData.pkl
```

# From synchronized data.
Start here if you want to reproduce the dataset after having synchronized the calcium imaging and behavior. 

8. Replicate the directory tree from `csstorage\Will\RemoteReversal` on a local drive. 
9. Copy `csstorage\Will\database.sqlite` to that same drive. It should live one directory above `RemoteReversal`. 
10. Transfer the following files from each session into their `HH_MM_SS` session folders on the local drive:
```
Assemblies.pkl
PlaceFields.pkl
PlaceFieldTrials.pkl
SyncedData.pkl
```
11. Run this on one session to verify that it works. 
```
from CircleTrack.MiniscopeFunctions import CalciumSession
C = CalciumSession(session_folder, local=True)
```
12. Run this on all mice:
```
from CircleTrack.RecentReversal import RecentReversal
RR = RecentReversal(list_of_mice, project_name="RemoteReversal", behavior_only=False)
```