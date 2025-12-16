The suite can be used to log data from all connected sensors to the systems local filesystem. The data to be logged can be configured per sensor, and various other log settings such as data rate and format can be selected as well. These settings are saved locally so when relaunching the suite the configuration will still be the same. While logging data, the connected sensors data charts and orientation view will continue to operate for data that is being actively logged.

**NOTE:** This is different from the logging functionality of a Data Logger sensor. The logging function of the suite allows any sensor to stream data and the suite parses and saves it to filesystem of the device running the suite, while a Data Logger sensor directly writes the data to its own Media/SD card. For more information, read the Data Logger Sensor section.

## Configuring
On the left hand side of the screen, select the **Data** window. The first window you see will contain the controls for logging, as well as the output folder configuration, and an event log for the Suite. At the top of the window, select the **Log Config** tab. This is the primary window for configuring the logging settings. The options it contains are:
* Header - Data from the message header that will be included in the response. Some options are forced enabled as they are required for the API to function.
   * Status - Error/Response code. 0 on success.
   * Timestamp - A 32-bit microsecond system timestamp
      * This value will wrap after about 1 hour, 11 minutes, and 35 seconds. To avoid wrapping, the 64 bit timestamp in the logging slots can be used instead.
   * Echo - The value 84.
   * Checksum - The binary checksum of the logged data.
      * If logging in ascii, this checksum will not match the checksum of the ascii data.
   * Serial - The serial number of the sensor.
   * Length - The number of bytes in the binary response message
      * If logging in ascii, this checksum will not match the number of ascii characters.
* Data Mode - Ascii or Binary
   * Ascii will produce a CSV, binary will produce a raw binary file that can be parsed later.
   * Binary mode produces smaller files, is faster, and data will lose no precision due to converting to a limited number of decimal places.
* Synchronize Timestamp - Will set the timestamp of every connected sensor to 0 when starting logging.
* HZ - The number of data samples taken per second.
* Duration - The number of seconds the logging will last. If 0, logging will last until manually stopped via the **Stop Logging** button.

Next is setting the actual data each sensor will log. This is done via the **Logging Slot Configuration** section. The data logged is determined by what commands are put into each logging slot. Each sensor has up to 16 available slots. The output file will contain the data in the same order as the slots are filled. Each sensor can have individually configured slots. The slots configured for each sensor, and the **General** slots will be saved and persist between application launches.

To configure the slots, you can either click **Select a Sensor** and then select a connected sensor to directly change its slots, or you can configure the **General** slots and apply those to the desired sensors. If using the **General** slots, press the **Apply to all sensors** button to copy the general settings to every connected sensor. Alternatively, use the **Select a Sensor** button to select a singular connected sensor, and then press the **Apply General** button to copy the **General** slots to only that sensor.

![log_config](https://github.com/user-attachments/assets/dcdefad0-269a-406a-80f0-3d2936b6478f)

## Running
Once configured, go back to the **Logging** tab in the **Data** window. Ensure the **Output Folder** is an acceptable location. You can modify the path or press **Select** to select a new folder. If the **Output Path** does not exist, it will be created when logging is started. Press **Start Logging** to start logging. Information about the logging session will be output to the event log at the bottom of the window, including the output file locations. Logging will stop either after **Duration** set in the **Log Config** tab has elapsed, or when pressing **Stop Logging**.

## Output Format
When logging, a folder will be created for that **Session**, with the name being the date/time, in the specified **Output Folder**.\
EX: `TSS_Suite/log_data/2025-12-05_18-14-24`

Inside the folder will be a `log.txt` file that contains the messages sent to the event log, as well as a folder for each sensor that was logging. The folder names will be the same as the connected sensors Tile/Device name. This name can be changed by going to the connected sensor's **Terminal** tab and changing the **Device Name** field near the bottom of the window. 

A sensor's log folder will contain a `settings.cfg` file that contains the settings that sensor had at the time logging was started. It will also contain the data file, which will be either `{device_name}.csv` or `{device_name.bin}` based on if the **Data Mode** in the **Log Config** was Ascii or Binary.

To see how to replay these data files in the suite, view the [Data Replay]() section of the wiki.

## Viewing Log Data Live
When logging starts, some parts of the suite will temporarily stop modifying/reading from the sensor to avoid affecting the data output of the log files. However, if the functionality you are attempting to use requires data that is being logged, it will still operate. For example, if you are logging **Tared Orientation**, the **Orientation** tab for that sensor will still update the visual sensors orientation, but if **Tared Orientation** is not being logged, the visual sensor will appear static. The same applies to the **Data Charts** tab. Any data being logged can be viewed in the **Data Charts** tab, but other data will show a static non-updating graph.

**Note:** The update rate of the data will stay at the rate set in the logging config. So if you are logging **Tared Orientation** at 10Hz, the **Orientation** tab will only update 10 times per second. 

## Data Logger Sensor
The logging section of the suite does not configure a Data Logger sensor's logging subsystem. The suite utilizes the Streaming API of a sensor to receive data from the sensor, which is then parsed locally, and saved to the local filesystem. A Data Logger sensor has a separate Logging API, unique to that sensor type, that allows the sensor itself to directly write formatted data to the sensors Media/SD card. As such, configuring the logging settings of a sensor in the Suite is **NOT** the same as configuring a Data Loggers Logging API settings. This section will go over the differences, and similarities.



#### Settings
The suites logging system utilizes the streaming API that all sensor's have. This means it uses settings such as `stream_slots` and `stream_hz`. The Data Logger Logging API utilizes the settings `log_slots` and `log_hz`. These settings are identical in how they operate, just apply to different systems. The reason for differentiation is that the streaming API is used by the suite for almost all its data needs, which means it is modifying these settings. To avoid the suite overwriting a users desired logging settings, causing them to receive undesired data if they were to connect to the suite and disconnect before starting to log via the button, the `log` settings are separate settings that will not be changed without explicit user input.

#### File Output
The file output/structure is nearly identical between the suites logging system and a Data Logger's logging system. The main difference is that the settings.cfg file produced by the suites logging system will include a comment at the top of the file with the suites version information (EX: `#Suite v2025.10.29`). This is done because the automatic loading of files for the replay windows must load the settings from the settings.cfg file to know how to parse the file. However, the suite and sensor utilize different setting names for determining what data is logged. This comment allows the suite to know which settings should be used to determine the contents of the data files.