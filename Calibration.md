The **Calibration** tab of a connected sensor allows viewing the current calibration, as well as performing calibration. Each components calibration is composed of a 3x3 matrix and a 3 value vector bias.

The default values for these are:\
$`matrix=\begin{bmatrix}1&0&0 \\0&1&0\\0&0&1\end{bmatrix}`$\
$`bias=\begin{bmatrix}0&0&0\end{bmatrix}`$

These values are then used to compute the corrected data from the raw data. The corrected data is computed via:\
$`\textit{corrected} =
\begin{bmatrix}
m_0 & m_1 & m_2 \\
m_3 & m_4 & m_5 \\
m_6 & m_7 & m_8
\end{bmatrix}
\left(
\begin{bmatrix}
b_0 \\
b_1 \\
b_2
\end{bmatrix}
+
\begin{bmatrix}
X_{\text{raw}} \\
Y_{\text{raw}} \\
Z_{\text{raw}}
\end{bmatrix}
\right)`$

### General Calibration Information
When calibrating the magnetometer, for best results, make sure your sensor is positioned at least 6 inches away from objects with magnetic properties that may cause interference. An example of objects that may cause this include:
* Items containing steel/iron
* Phones/Electronics
* Headphones/Earbuds
* Watches/Jewelry
* Keys
* Fans/Motors
* Tools
* Filing cabinets
* Steel tables/desks/shelves
   * Most desks contain unseen internal steel frames

<small>**Note:** Paramagnetic materials, such as aluminum, are generally fine to be nearby when calibrating.</small>

If the object you are going to mount the sensor to something that is magnetic, then you should instead calibrate the magnetometer while it is mounted to that object, while still avoiding other sources of interference. If doing this, we suggest first running a gradient descent calibration before mounting to calibrate the accelerometer, then mounting the sensor, and finally running a sphere calibration to more easily calibrate the magnetometer.

For optimal accuracy, the mag may need recalibrated depending on location if the magnetic field is significantly different from where it was calibrated. The gyro and accelerometer do not need recalibrated in different locations.

Once calibrated, the gyro matrix will look like the default while the other 2 matrices will be very close to the default. If any matrix deviates largely from all 1s on the diagonal there is likely a calibration problem.

## Gradient Descent Calibration
Gradient descent calibration computes the matrix and bias for the sensors accelerometer and magnetometer components. It is our most accurate form of calibration, but can be more difficult to perform in some situations, such as when mounted to a large object. The process involves matching the sensors orientation to 24 different orientations as they are shown on the screen.

To start the calibration, press **Gradient Descent Calibration**. You will be given a choice of which components to calibrate with them all selected by default. Press **Start**. Match the orientation on screen and press **Next** (You can also advance by pressing the *Space* or *Enter* key on your keyboard). Make sure to keep the sensor still until the on screen sensor starts moving to the next orientation. You can press the **Back** button to go back to gathering points for a previous orientation if you messed up. Once all points are gathered, the suite will take a moment to finish calculating the new calibration values, and then display them in the calibration window. Make sure to press **Commit Settings** in the settings tab to save the results across power cycle once done.

![](https://raw.githubusercontent.com/YostLabs/3SpaceSuite-Python/main/docs/assets/gifs/GradientDescent.gif)

**Note:** While the process can be done by hand with good results, for the best calibration, keep the sensor as still as possible and rotate between orientations at precise 90° angles. Contact us if you need suggestions for how to achieve this.  
**Note:** The orientations are gathered relative to each other. This means the direction you consider into the screen can be any direction on the North/West/East/South plane as long as you keep it consistent. However, up and down must match the direction of gravity. We generally suggest simply matching what is shown on the screen with what you physically see, so an axis pointing towards you on screen means that axis should point toward you physically.

## Sphere Calibration
Sphere calibration computes the matrix and bias for only the magnetometer. Its primary advantage is it is much easier to perform with no strict positioning requirements, allowing it to also be done after a sensor is already mounted to an object without worrying about correctly orienting the sensor during calibration. So while this does not compute the accel calibration like gradient descent does, the accel calibration does not noticeably change due to environment, while the mag may.

To start the calibration, press **Sphere Calibration**. A window will popup containing red, green, and blue arrows representing the sensor's axes, and an orange and yellow arrow to assist in point gathering. By rotating the sensor around, data points will be gathered to compute the calibration. 

![](https://raw.githubusercontent.com/YostLabs/3SpaceSuite-Python/main/docs/assets/gifs/SphereCalib.gif)

There are 2 values listed at the bottom of the window: 
* Samples: Represents the number of points gathered for computing the calibration. 
   * Higher samples is better. 
* Sparsity: represents the largest angle of no gathered points remaining. 
   * Lower sparsity is better.

The yellow arrow indicates where points will be gathered (the current magnetic vectors direction), and the orange arrow indicates an optimal location to gather a point to reduce sparsity.

To calibrate, we recommend first rotating the sensor all around until reaching a sparsity <= 30. Then, start rotating the sensor such that the orange arrow aligns with the yellow arrow. Doing this will reduce sparsity by gathering points in the areas most lacking points. The orange arrow will always point to the location lacking the most points, so don't be surprised at it jumping around as you bring it towards the yellow arrow.

The minimum recommended gathered values are 400 samples and <= 20 sparsity. For better results aim for a sparsity <= 10. You can continue even past that, but it becomes harder to decrease sparsity the lower it gets.

Once you have gathered a satisfactory collection of samples, press **Finish** and the calibration will be computed and applied to the magnetometer. Make sure to press **Commit Settings** in the settings tab to save the results across power cycle once done.

## Gyro Calibration
Gyro calibration produces the bias for the sensor's gyroscope component. If your sensor is constantly rotating even while not moving, it could be due to an incorrect gyro bias. To calibrate, rest the sensor on a still surface and press the **Auto Calibrate Gyros** button. The sensors LED will blink on and off until the process is complete. Once the LED is no longer blinking off it is complete and can be moved.

Make sure to press **Commit Settings** in the settings tab to save the results across power cycle once done.

**Note:** At the time of writing, the **Auto Calibrate Gyros** button is in the Orientation tab instead of the Calibration tab, but is planned to be moved. Additional UI feedback to indicate when the calibration is done will also be added at that time.