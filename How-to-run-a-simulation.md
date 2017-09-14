Once Python is configured, the following instructions work for Windows, Linux and macOS.

### Running with graphical interface
1. Open the source code directory and go to `SHARC\sharc`
2. Type `python main.py` to initialize the simulator
3. Click `START` button and chose the input parameter file
4. Simulation is running! Simulation results can be found in `output` directory. Click the `RESULTS` button to easily and quickly plot the partial results.

### Running without graphical interface
This option is useful for running bath simulations.
1. Open the source code directory and go to `SHARC\sharc`
2. Type `python main_cli.py` to initialize the simulator using the default input parameters file; or type `python main_cli.py -p parameters\parameters.ini` to specify the parameters file

Take care while running several simulations in the same directory because simulation results will overwrite previous results that may exist in `output` directory.