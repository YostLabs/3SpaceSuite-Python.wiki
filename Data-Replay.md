The **Data** window contains tabs that can be used to playback data files that have been gathered via the **Logging** subsystem in the Suite, or the **Logging** subsystem on a compatible sensor. Currently, the 3D visual of the orientation can be played back, and data charts for all recorded data as well. To utilize this system, a data file must be first loaded via the **Replay Config** tab, and then the data can be viewed via the **Orientation** and **Data Charts** tab.

**Note:** A playback window for EEPTS is planned to be created.

## Replay Configuration
To replay data, the files to view and its configuration must first be selected and loaded. To start, go to the **Replay Config** tab of the the **Data** window. Loading data involves two parts:
* The file containing the data to load
* The settings configuration describing how the data is stored.

The data being loaded can be stored in either *binary* or *ascii* format. The settings section must include the header information that was logged (if any) and the data that was logged in order to properly load. There are other settings that control how the data is interpreted/displayed, but are not necessary to be correct for successfully loading a file. Once the *Data File* is selected, and the *Settings* are set, pressing the **Load Data** button will read in the file and populate the **Orientation** and **Data Charts** tab.

To simplify loading data and settings, there are options to **Load from Folder** and **Load settings from file**. When logging, unless explicitly disabled, a *settings.cfg* is generated alongside the data file(s) containing all of the settings that were active on the sensor at the time logging started. The **Load settings from file** button can be used to select this file to automatically populate the settings portion of the configuration. Even simpler, the *settings.cfg* file is located in a folder alongside the data file(s). The **Load from Folder** button can be used to select a folder instead, and automatically populate both the *data file* selection, and the settings configuration. When using the **Load from Folder** option, the system will recurse into deeper folders until it finds a folder containing both the data file and *settings.cfg*. Therefore, if you are logging with only one sensor at a time, you can simply select the parent folder of the logging session rather than the folder specific to that sensor when using this option to load the data and settings.

**Note:** Both the suite logging system and sensor logging system creates the *settings.cfg* file. The only difference is that the suite version will contain a comment at the top of the file with the suites version information in it (EX: #Suite v2025.10.29). This is done because logging via the suite utilizes the *streaming* settings, while logging via the sensor utilizes the *logging* settings. This comment indicates the source and allows properly loading the *Slots* config from the correct property.

## Demo
![](https://github.com/YostLabs/3SpaceSuite-Python/blob/main/docs/assets/gifs/ReplayDemo.gif)

## Data Windows
All data windows are connected to each other via a shared playback bar at the bottom of the windows. The playback time will be displayed as a timestamp if the timestamp is included in the logging. If the timestamp is not included in the logging, it will instead be displayed in sample count.

Playback controls:
* Drag the playback bar to navigate
* Use the **Pause** and **Play** button to automatically advance and animate.
   * Speed will be based on the **Playback Speed** drag bar.
      * Max speed on drag bar can be exceeded by holding ctrl and clicking the drag bar, and manually entering a speed.
* Use *Left/Right Arrow Keys* to go frame by frame.

### Data Charts
Displays the selected axes from the data file in 1 or more data charts. The data axes that can be selected are limited to the data axes available in the data file.

### Orientation
Displays the orientation via a 3D visualizer with the sensor's model. For the orientation window to work, the orientation must have been logged in the data file that is currently loaded.

**Note:** Currently, the orientation window only works with the quaternion orientation (`untared_orientation` and `tared_orientation`). This will be fixed in a future update to work for all available orientation types.
