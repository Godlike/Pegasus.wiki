## Pegasus

[![Build Status](https://travis-ci.org/Godlike/Pegasus.svg?branch=master)](https://travis-ci.org/Godlike/Pegasus) [![Build status](https://ci.appveyor.com/api/projects/status/fnf0kri6wpyit1pi?svg=true)](https://ci.appveyor.com/project/ilia-glushchenko/pegasus)

### About
Pegasus is a cross-platform C++ game physics engine that is written with the data-oriented design in mind with minimum external dependencies (GLM and SPDLog). The aim of this project is to implement a robust, modern and simple to use API for game physics computations. The main motivation to write this engine was curiosity and desire to write physics code that utilizes a modern approach to software development, such as cache friendly code, high parallelization ability (CPU and GPU with CS), robust memory management with modern C++ standard versions.

* [Building and Running Demo](https://github.com/Godlike/Pegasus/wiki/Building-and-Running-Demo)
* [Features](https://github.com/Godlike/Pegasus/wiki/Features)
* [Architecture Diagram](https://github.com/Godlike/Pegasus/wiki/Architecture-Diagram)

<a target="_blank" href="https://discord.gg/kQVvHQg">
<img src="https://discordapp.com/assets/bb408e0343ddedc0967f246f7e89cebf.svg" alt="Join discord chat." width="100"><br>
</a>

## Overview

### Collision primitives 
Plane

![](https://dl.dropboxusercontent.com/s/efxep0mm48hqb5n/PlaneStatic.gif)

Box

![](https://dl.dropboxusercontent.com/s/xveqti9k1knzzwl/BoxDynamic.gif)

Sphere

![](https://dl.dropboxusercontent.com/s/ka70wayu5a4q77z/SphereDynamic.gif)

### Collision detection
Collision detection is handled using custom implementations of Jacobi Eigenvalue, Quickhull Convex Hull, Half-Edge Data Structure, CSO, GJK and EPA algorithms.

### Collision resolution
Collision resolution is based on the constraint collision model and implemented using such techniques as Sequential Impulses, Restitution Slop, and Warm Starting to help improve the overall stability of the system.

### Integration
Pegasus provides an API for creation of Dynamic and Static rigid bodies. Creating new simulation is as simple as creating new `Scene` object, and a population of the new `Scene` could be performed through high-level OOP based API or through low level Functional handle-based API, which provides a developer with the flexibility when performance is needed.

![](https://dl.dropboxusercontent.com/s/3ppn652zd5m0frf/StaticBox.gif) 

![](https://dl.dropboxusercontent.com/s/7hq5jr4h5eyanet/Spheres.gif)

![](https://dl.dropboxusercontent.com/s/x5wua19ianweu1n/SpheresInTheBox.gif)