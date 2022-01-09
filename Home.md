**Written by:** [Erick Mejia Uzeda](https://github.com/erickmu1)

Welcome to the Caffeine wiki! Development is done in ROS melodic on Ubuntu 18.04 LTS.
> The information here is intended to help you get started to work on Caffeine.

## Setting up the Environment ##
Caffeine is developed using the Robot Operating System (ROS) which is primarily supported on Ubuntu.
> **NOTE:** each distribution of ROS is specific to a version of Ubuntu

The tricky part in setting up your environment is installing Ubuntu. Our suggestion is to dual-boot over using a Virtual Machine since we run simulations in Gazebo. Here are a few resources for dual-booting:
- [[Dual Booting Ubuntu on Windows]]
- [[Dual Booting Ubuntu on Mac]]

Once you have installed Ubuntu, head over to the [README](https://github.com/UTRA-ART/Caffeine/blob/master/README.md) to complete the installation of ROS melodic.
> **NOTE:** probably should make a shell script to automate the installation of ROS and the dependencies we use

## Learning Resources ##
Below you will find resources linking either to other sections of the wiki or external documentation coming from the ROS wiki, GazeboSim and such. The 3 **Fundamentals** point to wikis that provide an overview on the fundamentals for each of their respective sections. The goal of those wikis is to provide enough background so that one feels ready to start a task pertaining to that section. The overall goal of all these references is to make finding information you are looking for and knowing what information to look for faster and easier!

### [[Git / GitHub Summary]] ###
- [[Git Guide]]
- [[GitHub Guide]]

### [[ROS Fundamentals]] ###
- [What is ROS?](https://www.ros.org/about-ros/)
- [ROS architecture](http://wiki.ros.org/ROS/Concepts)
  - [ROS nodes](http://wiki.ros.org/Nodes)
  - [ROS topics](http://wiki.ros.org/Topics)
  - [ROS workspaces](http://wiki.ros.org/catkin/workspaces)
  - [ROS packages](http://wiki.ros.org/Packages)
- [ROS graph](http://wiki.ros.org/rqt_graph)
- [ROS transforms](http://wiki.ros.org/tf)
- [ROS commands](http://wiki.ros.org/ROS/CommandLineTools)
- [Conventions used in ROS](https://www.ros.org/reps/rep-0103.html)

### [[Simulation Fundamentals]] ###
- [Gazebo](http://gazebosim.org/tutorials)
  - [Plugins](http://gazebosim.org/tutorials?tut=ros_gzplugins)
  - [World Creation](http://gazebosim.org/tutorials?cat=build_world)
- [RViz](http://wiki.ros.org/rviz)
  - [[Custom RViz Configuration]]
- [URDF](http://wiki.ros.org/urdf/Tutorials)
  - [[Caffeine Robot Description File Structure]]
  - [[Publishing the TF Tree]]

### [[Navigation Fundamentals]] ###
- [[Odometry General Information]]
  - [[Configuring Odometry in ROS]]
- [[Understanding the Navigation Stack]]
  - [Occupancy Grid](http://docs.ros.org/melodic/api/nav_msgs/html/msg/OccupancyGrid.html)
- [RTAB Map](http://wiki.ros.org/rtabmap_ros) (Optional)
- [[Using AMCL to Localize Against a Static Map]] (Optional)