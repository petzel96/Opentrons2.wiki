## Problem
Every time you want to make a change in a script you need to reupload it to the app and calibrate everything new. Even the uploading alone takes a long time. And because we ran into problems calibrating we were looking for another way.

## Using Jupyter Notebook

1. Connect the robot with the app, load the script and calibrate like everytime
2. Disconnect the robot in the app
3. Open jupyter notebook on the Robot by writing the following in your browser:
   - `[Robot-ip]:48888 You can find the IP of the robot in the app
4. Import necessary libraries and run robot.connect() 
  - `from opentrons import robot, labware, instruments, protocol_api, containers`
  - `robot.connect()`

Now you can run every command you would like without having to re-calibrate the robot. 
Note that the notebook is saved on the robot itself not your machine. To save it on your machine you need to download it onto your machine. 