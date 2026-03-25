# Ignition Gazebo Custom PNG Maps

This repository contains custom line-following tracks and maps designed for testing robots in Ignition Gazebo.

## How to Use These Maps

### 1. Download the Repository
Clone this repository to your computer. It is recommended to clone it into a folder named `track` in your home directory:
`git clone https://github.com/teyzhonghern/png-map.git ~/track`

### 2. Update the SDF File Paths
Before running the simulation, you need to update the file paths inside the `.sdf` files to match your own computer's username. 
Open the `.sdf` file for the map you want to use, find any absolute file paths, and change the username `tey` to your actual Ubuntu username.

### 3. Launch the Map
To load a map in Ignition Gazebo, run the `ign gazebo` command followed by the exact path to the map's `.sdf` file. 

**Important:** Because some folder names contain spaces, you **must** wrap the file path in quotation marks (`""`).

**Example Launch Command:**
`ign gazebo "/home/<your_username>/track/black curve curve line/brack curve curve line.sdf"`

*(Change `<your_username>` to your actual username, and swap out the folder and file names depending on which map you want to run!)*
