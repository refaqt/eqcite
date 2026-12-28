# 2026-04-22 — Instructions for the first code restructure

**Role(s):** software

The original brief, kept without changes. File paths are the ones from that date.

## Goal

We are going to restructure the code in @src/frf-estimation.py , @src/simulate_system.py , @src/stability_lobe_diagram.py and @src/stability_measurement.py , and create new files [main.py](http://main.py), and load_data.py.

Figure out how to structure the code in the cleanest way based on the guiding structure below. Also figure out how the structure is interconnected and how data from one file feeds into the next and how everything is made consistent.

Delete @docs/specs/frf-estimation-specifications.md and rewrite all the specs in @docs/specs/Specifications.md. Do not leave anything in there that is not relevant anymore.

Structure the code such that later, we can build a GUI around it.

## Structure and clarifying details

Below is an overview of the files and their desired function. If you think there is a better way to structure the files, make a suggestion.

- [main.py](http://main.py):
  - User sets the parameters of the system, data manipulation, simulation, analysis and results
  - Executes all the sub-programs
- load_data.py
  - Loading of the data from files or generate time-data from simulation
  - assign the data to a certain measurement direction, x or y.
  - set which channel is used for which sensor location
  - which sensitivities and constants should be used with each sensor and equation
  - the equations that turn the sensor data into new variables for further processing
- [frf-estimation.py](http://frf-estimation.py)
  - calculation of the FRF based on the variables created in load data.
  - When using simulation, estimating the FRF based on time-data simulation or using the transfer functions of the simulations directly.
- simulate_system.py
  - generation of the transfer function of the system
  - generation of artificial data from a model of a mechanical system
- stability_measurement.py
  - calculation and visualization of the stability of the milling process using a spectrogram
- stability_lobe_diagram.py
  - Calculation of the stability lobe diagram (SLD) based on the transfer function or FRF

## Some details of load_data.py

- The file names indicate with _x or _y in which measurement direction the data was captured. If that is not in the file name, ask the user.
- There should be files loaded for x and for y. If only one direction is loaded, this is ok, but than the results that come after are affected.
- We measure with a bunch of sensors. Each of the sensors has a certain sensitivity assigned to it (previously r_a and r_u) that convert the voltage to a meaningful unit. Find a clever and lean way to assign these sensitivities without creating a different variable for each sensitivity. Perhaps you use a dict? Make it easy to add additional sensitivities if needed.
  - a_5g = 1 * 9.81 / 0.2 # Accelerometer sensitivity (m/s²/V)
  - a_50g = 1 * 9.81 / 0.04 # Accelerometer sensitivity (m/s²/V)
  - F_1x = 1 / (1 * 2.5e-3) # Force hammer sensitivity (N/V)
  - F_10x = 1 / (10 * 2.5e-3) # Force hammer sensitivity (N/V)
- There were a number of sensor locations throughout the experiments. Below are the sensor locations and the default measurement channels in the csv files, and which sensitivity is associated with it by default. I also add the equations that need to be used in the simulations here. The measurement configurations case1 and case2(x and y) will be removed. x_tool and y_tool are transfered to other measurement cases.
  - acc_workbed_x
    - Previously A4 in case1 and case2_x
    - Channel 4
    - a_5g
  - acc_workbed_y
    - Previously A5 in case1, and A4 in case2_y
    - Channel 5
    - a_5g
  - acc_tool_x
    - Previously A7 in case2_x
    - Channel 6
    - a_50g
  - acc_tool_y
    - Previously A5 in case2_y
    - Channel 6
    - a_50g
  - acc_spindle_collar_x
    - Channel 6
    - a_50g
  - acc_spindle_collar_y
    - Channel 6
    - a_50g
  - acc_spindle_top = z_spindle * cos(pi / 2 - beta2) + y_spindle * cos(beta2)
    - Previously A0 in case3
    - Channel 0
    - a_5g
  - acc_spindle_left = -x_spindle * cos(alpha1) + y_spindle * cos(beta1) + z * cos(pi/2 - beta1)
    - Previously A1 in case3
    - Channel 1
    - a_5g
  - acc_spindle_right = x_spindle * cos (alpha1) + y_spindle * cos(beta1) + z * cos(pi/2 - beta1)
    - Previously A2 in case3
    - Channel 2
    - a_5g
  - hammer_x
    - Previously A6
    - Channel 8
    - F_10x
  - hammer_y
    - Previously A6
    - Channel 8
    - F_10x
- The user loads a .json configuration file to assign the right channel to a certain sensor location for each measurement direction and use the right sensitivity
- If there are certain channels missing, the program gives an error and stops.
- The user sets in the code which json configuration file should be used. Generate example json files and store them in the config folder.
- Sensor configurations and equations:
  - outputs
    - x_spindle = (acc_spindle_right - acc_spindle_left) / cos(alpha1) - acc_workbed_x
    - y_spindle: the previous formula in @src/frf-estimation was wrong. It should be:
      - y_spindle = (acc_spindle_top / cos(pi/2 - beta2) - (A2 + A3) / (2 * cos(pi/2 - beta1))) / (1 / tan(beta2) - 1 / tan(beta1)) - acc_workbed_y
    - z_spindle = (acc_spindle_top - y_spindle * cos(beta2)) / cos(pi / 2 - beta2)
    - x_tool = acc_tool_x - acc_workbed_x
    - y_tool = acc_tool_y - acc_workbed_y
    - IMPORTANT: Check if these equations are consistent with the equations of the sensor locations above.
  - inputs
    - measurement in x-direction:
      - F_x = hammer_x
    - measurement in y-direction
      - F_y = hammer_y
  - Default values of parameters:
    - alpha1 = 57.1715 * np.pi / 180 # Angle in radians
    - beta1 = 76.8368 * np.pi / 180 # Angle in radians
    - beta2 = 85.2045 * np.pi / 180 # Angle in radians

## Some details of simulate_system.py

- Transfer functions x/F_x and y/F_y are calculated based on a model
- The parameters of the model are set in the configuration json file.
  - Currently a simple mass-spring-damper model.
- the input and output are set by the user in the json configuration file
- F_x and F_y are then simulated
- x and y are then simulated by calculating the response of x/F_x with F_x as input and y/F_y with F_y as input.
- x and y are then mapped to x_tool and y_tool, and x_spindle and y_spindle. These variables are then used to calculate all the sensor values in all the different configurations. The equations are already listed above. Do not duplicate the equations, but use one file where the equations are coded as a function that can then be used here in the simulation.

## Some details of [frf-estimation.py](http://frf-estimation.py)

- The user chooses if the FRF is calculated based on time-data generated in the simulation or if the transfer function of the simulation is used directly.
- The user sets the inputs and outputs of the FRF:
  - Default example:
    - input x/F_x: F_x
    - output x/F_x: x_tool
    - input y/F_y: F_y
    - output y/F_y: y_tool

## Some details of stability_lobe_diagram.py

- Don’t do anything with this one yet.

## **User flow**

- The user sets the inputs and parameters in a json file.
- The user sets the parameters of the program in main
- The user executes [main.py](http://main.py).
- The following results are shown (if the user requested them and/or provided the right data)
  - Transfer function of the simulated system
  - The simulated input and output variables
  - The raw input data, separate plots for each channel, in each plot the raw signal and subsequent filters.
  - The calculated sensor variables using the sensitivies, raw and using subsequent filters
  - The calculated variables x_spindle, x_tool, etc., raw, using subsequent filters and with windowing, also showing the window in a dashed line.
  - FFT of the inputs (x and y)
  - FFT of the outputs (x and y)
  - FRFs
  - negative of the real parts of the FRFs (now we don’t calculate the negative)
  - any other figure I forgot (ask me)
  - the spectrogram
  - the stability lobe diagram outputs (but we’ll do that later).

## Additional instructions and cautions

- Do not create duplicates of codes or functions. The architecture should be such that functions are defined once and then used in multiple locations. Make sure to clean up the code such that this is achieved.
- Try to use existing Python packages as much as possible. Do not recreate already existing functions.
- [frf-estimation.py](http://frf-estimation.py) does not feed into stability_measurement.py. It uses functions of it though, but no results, I think.
- Sensor configuration and sensitivity settings shouldn’t be hardcoded in a python file. For example, if I change the channel and sensitivity associated with acc_workbed_x, I don't want to edit this in a .py-file. This should be edited in a json file instead. The user can then generate configuration files for every analysis and doens't need to change the python files every time. Do you understand what I mean? Channels and configurations and sensitivities can change in every experiment, but the code should be able to handle that without having to change hard-coded things.
- The sensitivity names and numeric values should be in a separate json file than the configuration of the experiment, because it needs to be reused by multiple experiments.
- the equations can be coded into the py-file though.
- In one configuration file, there can be one or two measurement directions and one or two locations of measurement files. If both x and y are available, both x and y are analyzed.
- Remove all tkinter and CLI interactions from the files.
- If FRF-estimation is done, there is no stability_measurment and vice versa. The configuration file should indicate which type of analysis is done.
- paths to configuration files are hard-coded for now.
- move the following files to src/tools:
  - @src/g-code-spindle-ramp.py
  - @src/live_frequency.py
  - @src/fill_channels.py
  - @src/data-acquisition.py
- Move these to src/legacy:
  - @src/int-accelerometer.py
  - @src/eccentric-mass-frf.py
- data can be found in the following folder: I:\Shared drives\3 - Refaqt\Projects\2025-03 AQTUATOR\Development\7. Testing\Machine FRF and stability\2026-02-19_001_tap_tests
