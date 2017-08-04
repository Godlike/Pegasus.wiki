### On Ubuntu:
_Tested on Ubuntu 16.04._

Install essential components:
`sudo apt-get install build-essential git cmake gcc g++`

Install dependencies:
`sudo apt-get install freeglut3 freeglut3-dev libglew1.5 libglew1.5-dev libglu1-mesa libglu1-mesa-dev libgl1-mesa-glx libgl1-mesa-dev libxtst-dev xvfb libxmu-dev libxi-dev`

Clone and initialize:
`git clone git@github.com:Godlike/Pegasus.git && cd Pegasus && git submodule init && git submodule update`

Build:
`mkdir build && cd build && cmake .. && make && chmod +x ./PegasusPhysics`

Run the demo:
`./PegasusPhysics`

### On Windows:
_Tested on Windows 10._

1. [Download GitHub Windows client](https://desktop.github.com/)
2. Clone repository with the application from `git@github.com:Godlike/Pegasus.git`
3. [Download CMake GUI for Windows](https://cmake.org/)
4. Create a Visual Studio Project using CMake GUI
5. Open the project in VS, build it and run the demo
