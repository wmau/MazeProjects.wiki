# Folder locations
To add a new dataset, it is important that the mouse has finished all 5 days of the experiment (Training1-4 and Reversal). 

First, add the mouse name, birthdate, and sex to the Excel spreadsheet mouse_info.csv in `csstorage\Will`. Make sure the mouse name is unique. 

Data from Miniscope and behavioral recordings should be moved to `csstorage\Will\RemoteReversal\Data` and should follow the folder hierarchy of mouse -> day (YYYY_MM_DD_GoalsX, where X∈[1-4] or YYYY_MM_DD_Reversal) -> session (HH_MM_SS). 

# Minian
Run the first session through Minian to get the optimal Minian parameters based on visual inspection. These will be your parameters for the same animal across sessions. Save the `.ipynb` to the session folder using the naming convention `MouseName_YYYY_MM_DD.ipynb`. Repeat for all sessions.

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

When you are finished with this step, run `P.final_save()`. 

# Cell registration
First we will convert the matrices of spatial footprints into `.mat` format. To do this, run:
```
from CaImaging.CellReg import SpatialFootprints
S = SpatialFootprints(mouse_folder)
S.make_mat()
```
Make sure `S.session_paths` is a list of session folders. `S.make_mat()` will make `.mat` files from all the sessions discovered. 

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
This will take a minute to run. 