The **Data Charts** tab of a connected sensor allows viewing any of the sensor's data via multiple live chart views. The data shown is configurable, as well as the layout. The x-axis is the sensor's timestamp in seconds, and the y-axis is the value of the data that is selected to be shown (units specific to individual data).

**Note:** The data chart view will continue to function even when logging, however it will only update the charts of data that is being streamed, and the update rate will match the logging rate. The x-axis will also change to be sample count if no timestamp is included in the data that is being logged.

## Demo
![](https://github.com/YostLabs/3SpaceSuite-Python/blob/main/docs/assets/gifs/DataCharts.gif)

## Configuring
To change the data that is shown on any graph, click the name of the data that is above the chart. This will open a searchable drop-down. Either scroll and select the desired data, or begin typing in the name of the data to filter the options shown.

## Layout
Minor changes to the layout of the charts in the window can be made by clicking the **Configure** button and using the **#Rows** and **#Cols** sliders.

## Pause/Resume
The **Pause** button can be used to freeze the currently displayed data. Doing so will make it so that hovering over the charts displays across all charts the precise value of the data at that location. Horizontal zooming and dragging is also enabled at this time. To unfreeze the charts, press **Resume**.

## Popout
The **Popout** button creates a new window with the current configuration of the **Data Charts** window. The new window's configuration is no modifiable once made, so ensure the configuration is set before **Popout** is pressed. Any number of popout windows can be made at once. This allows viewing more data then is otherwise possible with just one window, or viewing data charts at the same time as viewing other windows, such as a replay window, or a sensor's orientation view.