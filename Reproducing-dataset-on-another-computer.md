Clone the following repositories: 
https://github.com/wmau/MazeProjects (this one)
https://github.com/wmau/CaImaging
https://github.com/wmau/memory_flexibility (private)

1. Replicate the environment. MazeProjects should have an updated `environment.yml`. 
2. Set up a PyCharm project or somehow `sys.path.extend()` the paths of all of these repositories so that imports work. 
3. If you are adding a new mouse 

# From processed data.
Start here if you want to reproduce the dataset from ezTrack outputs + Minian + CellReg outputs. Do NOT run anything in this section or you risk overwriting my data. 
1. Run below:
```
from CircleTrack.BehaviorFunctions import Preprocess
P = Preprocess(session_folder)
```
2. `P.find_outliers()` to find mistracks if you want. Or assume they are accurate.
3. `P.final_save()`. 
4. Run below:
```from CircleTrack.MiniscopeFunctions import CalciumSession
C = CalciumSession(session_folder, local=False)
```

# From synchronized data.
Start here if you want to reproduce the dataset after having synchronized the calcium imaging and behavior. 
1. Transfer the following files to a local drive. 

