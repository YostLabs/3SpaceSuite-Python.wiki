Every sensor available for connection will be present in the selection banner on the left of the window. This includes sensor's connected via USB or nearby BLE sensors. Upon selection, a connect window will be displayed. After clicking **Connect**, the suite will attempt to establish communication with that sensor and then display its **Orientation** window.

The connection will be displayed as the sensor's name as determined by the port/interface, as well as information about the connection type and sensor type if possible.

**Note:** It is possible to see multiple connection options for the same sensor, such as *Serial* and *BLE*.

# Demo
![](https://github.com/YostLabs/3SpaceSuite-Python/blob/main/docs/assets/gifs/IntroConnect.gif)

# Advanced
The detected sensors available for connection are based on properties specific to the interface type. Sometimes, those properties may be slightly different in special circumstances or deliberately changed by the user causing them to not automatically be recognized as potential sensors. This section covers how to handle filtering sensors and changing search properties.

Each connection interface has multiple options available under the **Connection** menu bar item.

## USB/Serial/Uart
Options under **Connection/Serial**:
| Option | Description |
|--------|-------------|
| Enabled | If enabled, sensor's using this connection type will appear in the connection list |
| Show Unknown | If enabled, all USB/Serial devices will be shown, regardless of if the PID/VID match expected sensor values |

A sensor is detected over USB via its PID and VID. Typically, there is no issue with this. However, if the sensor is connected to a computer via a USB to Serial/Uart converter, the VID/PID detected will be that of the converter rather then the sensor, and will not be detected. This can still be connected to by enabling the **Show Unknown** option, and then selecting and connecting to the port the converter is on.

## BLE
Options under **Connection/BLE**:
| Option | Description |
|--------|-------------|
| Enabled | If enabled, possible BLE connections will appear in the connection list |
| Show Hidden | If enabled, displays BLE devices that have a name that do not match the *filter* |
| Filter | The device will only be shown if its BLE name starts with this value |
| Modify Profiles | Allows modifying the BLE service UUIDs detected |

A sensor is detected over BLE by determining if it has the Nordic Uart Service available. Because this does not rule out other devices that may use this common profile, the list is further filtered by requiring the name to start with our default BLE name prefix of `YL-TSS-`. However, the user is able to change the BLE name of a sensor such that it would no longer match the default **filter**. Therefore, the **filter** can be modified to match a custom user-defined pattern. Alternatively, **Show Hidden** can be checked to ignore the **filter** entirely and show all nearby devices with the Nordic Uart Service available.

Once a device has been successfully connected to over BLE, its MAC address is added to a list of *known* devices. If a device is *known*, it will be detected regardless of if it matches the **filter** or not.

The **Modify Profiles** option is primarily used to allow the suite to work with any of our products that are **Custom Developed** and may utilize a different profile.