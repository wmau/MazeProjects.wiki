# Folder structure and SQLite database
To add a new dataset, it is important that the mouse has finished all 5 days of the experiment (Training1-4 and Reversal). 

First, add the mouse name, birthdate, and sex to the Excel spreadsheet mouse_info.csv in `csstorage\Will`. Make sure the mouse name is unique. 

Data from Miniscope and behavioral recordings should be moved to `csstorage\Will\RemoteReversal\Data` and should follow the folder hierarchy of mouse -> day (`YYYY_MM_DD_GoalsX`, where X∈[1-4] or `YYYY_MM_DD_Reversal`) -> session (`HH_MM_SS`). 

Next, we will add the new dataset and its metadata (mouse info, file paths, etc.) into the SQLite database that lives in `csstorage\Will\database.sqlite`. To do this, run: 

```
from CircleTrack.sql import Database
with Database(directory=r"Z:\Will", from_scratch=True) as db:
     db.create()

If you are going to load data locally, move the `database.sqlite` folder into your local drive. 
```

Check that the mouse and its associated sessions have been added to the SQLite database using DB Browser for SQLite. There are three tables: mouse, project, and session. The mouse database should have the new mice data and the session database should have the new session directories. 

# Minian
Run the first session through Minian to get the optimal Minian parameters. These will be your parameters for the same animal across sessions. Save the `.ipynb` to the session folder using the naming convention `MouseName_YYYY_MM_DD.ipynb`. Repeat for all sessions.

# Behavior
My pipeline is set up to read both DeepLabCut (DLC) and ezTrack outputs. We will ignore DLC because the pipeline is too complicated and not worth documenting. To prepare the data for ezTrack, concatenate the behavioral files using the command below:
```
from CaImaging.util import concat_avis
concat_avis(folder_containing_behavioral_avis, delete_original_files=False)
```
Once you are comfortable with the function, you can set `delete_original_files` to `True` to save disk space. 

Run the output file, `Merged.avi` through ezTrack. 

Next, we do manual correction of behavioral tracking. Sometimes ezTrack loses track of the mouse. We will correct these manually. Run the following command:
```
from CircleTrack.BehaviorFunctions import Preprocess
P = Preprocess(session_folder)
```
Note we pass `session_folder` through `Preprocess()`, the HH_MM_SS directory, not the folder containing the `Merged.avi`. 

Run `P.find_outliers()`. This will plot the velocity of the mouse as a function of time. You want to identify time stamps where the mouse seemingly teleports (has a huge spike in velocity) and correct them. Click the plot right before one of these spikes. If there are a lot, try changing the ezTrack parameters to improve tracking. If that doesn't work, sorry you're gonna do a lot of clicking. Or try DLC. 

After clicking the velocity plot, an image will pop up of the mouse on the track and there will be a red dot indicating ezTrack's location of the mouse. You can scroll through frames using the arrow keys. If there is a frame where the red dot is not on the mouse, click on the mouse and it will automatically register your click as the new position of the mouse. Keep scrolling through frames and repeat until you have finished a chunk of frames where ezTrack lost track of the mouse. Hit the down arrow to quit this section. 

Run `P.quick_manual_correct()` to repeat these steps, but skipping the step where you have to specify which frame to jump to. This function will automatically jump to frames where the mouse is teleporting. You still have to hit the arrow keys to scroll and the down arrow to jump to the next chunk of frames. 

When you are finished with this step, run `P.final_save()`. You're now done with behavioral tracking for this session. Repeat for every session. 

# Cell registration
First we will convert the matrices of spatial footprints into `.mat` format. To do this, run:
```
from CaImaging.CellReg import SpatialFootprints
S = SpatialFootprints(mouse_folder)
S.make_mat()
```
Before running `S.make_mat()`, make sure `S.session_paths` is a list of session folders. `S.make_mat()` will make `.mat` files from all the sessions discovered. 

Open Matlab and run `CellReg;`. A GUI should pop up. 

Load sessions: Hit `Load new dataset` and select the `.mat` files you just saved. For microns per pixel, use `2`. Save data to `...\SpatialFootprints\CellRegResults`, which should have been automatically created by `S.make_mat()`. Proceed after the data has loaded in (CellReg will tell you). 

FOV alignment: Select the `Translation only` alignment type and hit `Align sessions`. This might take a while. Verify that the FOVs look well-aligned using the figures that pop up. Proceed if it looks good. 

Probabilistic modeling: Simply hit `Compute Model`. 

Initial cell registration: I have been using `Spatial correlation` with a correlation value of `0.65`. Hit `Register cells`. 

Final cell registration: Same `Spatial correlation` value. Hit `Register cells`. 

Next, we switch back to Python and save the CellReg outputs in a Python-friendly format. Run:
```
from CaImaging.CellReg import CellRegObj
C = CellRegObj(CellRegResults_folder)
```
This will take a minute to run and will load up the `.mat` files, do appropriate transformations, and save them as Python-friendly `.pkl` files. Future functions will call `CellRegObj` in order to load in `.pkl` files that it saved to your disk. After that you're done with cell registration.

# Combining behavior and calcium imaging
Next, we create the class instance and save `.pkl` files of high-level processed data. Run:
```
from CircleTrack.MiniscopeFunctions import CalciumSession
C = CalciumSession(session_folder, local=False)
```
This will do a lot of stuff. It will sync miniscope and calcium imaging, compute place fields, compute ensembles, etc. Some of these steps will save `.pkl` files to your session folder because they take a long time to compute. 

After this finishes running, we will transfer the `.pkl` files locally for faster loading. Make a copy of the session folder with identical directory hierarchy under `D:\Projects\RemoteReversal\Data\MouseName\Date\Session`. However, you no longer need any video files in the local disk. And you should not need any Minian files either (those should be saved in `SyncedData.pkl`). Running `C = CalciumSession(session_folder, local=True)` should now work and should load in your data faster than `local=False`. Note that the `session_folder` input will still be the csstorage path, NOT the local path. My function automatically redirects to the local directory. This is vestigial behavior and not optimal so sorry.

# Loading up the entire dataset
In `CircleTrack.RecentReversal`, if you ran any aged mice, add them to the `aged_mice` list at the top of the `.py` file. Any mice not in this list will automatically be classified as young. Now, run the following: 
```
from CircleTrack.RecentReversal import RecentReversal
RR = RecentReversal([
            "Fornax",
            "Gemini",
            "Janus",
            "Lyra",
            "Miranda",
            "Naiad",
            "Oberon",
            "Puck",
            "Sao",
            "Titania",
            "Umbriel",
            "Virgo",
            "Ymir",
            "Atlas",
            "NEW MOUSE NAME"
        ],
        project_name="RemoteReversal",
        behavior_only=False,
    )
```

# Adding new data to a chemogenetics study
To add new data to a chemogenetics study using either DREADDs or PSAM, follow the same directions as above, but omitting all the calcium imaging related items. Just add the mice to the SQLite database and follow the steps for Behavior. Then instead of `CircleTrack.RecentReversal`, go to `CircleTrack.Chemogenetics` and add mice to the `grouped_mice` dictionary under the appropriate actuator (DREADDs or PSAM). Then run:
```
from CircleTrack.Chemogenetics import Chemogenetics
C = Chemogenetics(mice, actuator="DREADDs" or "PSAM")
```
Replace `mice` with the appropriate list of mice. The list as of this writing is described in the `__main__` of `CircleTrack.Chemogenetics`, which has certain exclusions. 

Currently there is no infrastructure that supports calcium imaging mice that also undergo some chemogenetic manipulation. However, the `RecentReversal` class could be modified to do this. 