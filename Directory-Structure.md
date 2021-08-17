*Up to date as of September 1st, 2021*

# Current Directory Structure Summary
Below is a diagram summarizing the directory structure and relevance of each folder. There are additional sub-sections that expand upon the summary of some files/directories.

Comments are included in the diagram and are denoted with `#`'s.

```
tello-waypoint # project root dir
+-- assets # store the images for ReadMe file
+-- C# app
    +-- Basic_GUI # manual mode: Let users control Tello using key pressed 
    +-- FlightPlan # Instruction-like auto mode: send a set of consecutive instructions for Tello to follow 
    +-- package # Default package files
    +-- TelloLib # Default package files
    +-- TelloLogParser # Default package files
    +-- Tello_GUI.sln # Solution startup file

```

## `Tello_GUI.sln`

This is the Solution startup file, you should open this file using Visual Studio to access all the other directories of the C# app. To run both the manual and the instruction mode, you have to connect your Tello to the computer via a Wifi connection. Once the drone starts up, it can be found in the wifi setting, simply click on it and connect.

## `Basic_GUI `

Once the project is started up, you can access and run this mode on the directory bar (refer to the picture below)
![alt text](https://github.com/nhatduy227/Tello_waypoint/blob/master/assets/directorybar.jpg) <br />


The UI of this mode looks like this: <br />
![alt text](https://github.com/nhatduy227/Tello_waypoint/blob/master/assets/manual.jpg) <br />

## `FlightPlan`

Once the project is started up, you can access and run this mode on the directory bar (refer to the picture below)
![alt text](https://github.com/nhatduy227/Tello_waypoint/blob/master/assets/directorybar.jpg) <br />
The UI of this mode looks like this: <br />
![alt text](https://github.com/nhatduy227/Tello_waypoint/blob/master/assets/auto.jpg) <br />

## `References`

Visit this video for a detail demo of the app: [Tello-demo](https://www.youtube.com/watch?v=WKtO8vo7Vb0)

