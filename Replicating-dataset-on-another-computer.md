# Instructions
You can start from any of the sections listed here, with later sections corresponding to progressively more and more processed data. Some of these involve manual correction, so there is significant time savings with each section. To fully replicate the dataset as of June 10, 2022 on a drive separate from `csstorage`, you will need to follow these instructions and perform each step for each session and each mouse. 

# Setup.
1. Clone the following repositories: 
https://github.com/wmau/MazeProjects (this one)
https://github.com/wmau/CaImaging
https://github.com/wmau/memory_flexibility (private). 
2. Replicate the environment. MazeProjects should have an updated `environment.yml`. 
3. Set up a PyCharm project or somehow `sys.path.extend()` the paths of all of these repositories in order for imports to work. 

# From raw-ish data.
Start here if you want to reproduce the dataset from ezTrack outputs + Minian + CellReg outputs. 

4. Run below:
```
from CircleTrack.BehaviorFunctions import Preprocess
P = Preprocess(session_folder)
```
5. STOP here if `P.meta["folder"]` is anything in `csstorage/Will` or you risk overwriting my data. Otherwise, run `P.find_outliers()` to find mistracks if you want. Or assume they are accurate. 
6. `P.final_save()`. This saves a `csv` called `PreprocessedBehavior.csv` in the session folder.

# From manually corrected behavior data. 
Start here if you want to reproduce the dataset after manually corrected behavior data (`PreprocessedBehavior.csv`). Starting from here will significantly reduce the time you spend manually correcting behavior mistracks. 

7. Run below:
```
from CircleTrack.MiniscopeFunctions import CalciumSession
C = CalciumSession(session_folder, local=False)
```

This should take a few minutes per session for it to run permutation tests to do place cell significance detection. 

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