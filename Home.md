**Written by:** [Erick Mejia Uzeda](https://github.com/erickmu1)

Welcome to the Caffeine wiki! Development is done in ROS melodic on Ubuntu 18.04 LTS.
> The information here is intended to help you get started to work on Caffeine.

## Setting up the Environment ##
Caffeine is developed using the Robot Operating System (ROS) which is primarily supported on Ubuntu.
> **NOTE:** each distribution of ROS is specific to a version of Ubuntu

The tricky part in setting up your environment is installing Ubuntu. Our suggestion is to dual-boot over using a Virtual Machine since we run simulations in Gazebo. Here are a few resources for dual-booting:
- Dual-booting [Ubuntu on Windows](TODO)
- Dual-booting [Ubuntu on Mac](TODO)

Once you have installed Ubuntu, head over to the [README](https://github.com/UTRA-ART/Caffeine/blob/master/README.md) to complete the installation of ROS melodic.
> **NOTE:** probably should make a shell script to automate the installation of ROS and the dependencies we use

# Learning Resources #
In the interest of time, we put links to external documentation to help get you accustomed with key concepts in ROS that pertain to Caffeine.
> **TODO:** Add summaries for main sections to avoid viewers having to navigate through large documentation

## ROS Fundamentals ##
- [What is ROS](https://www.ros.org/about-ros/)
- [ROS architecture](http://wiki.ros.org/ROS/Concepts)
- [ROS nodes](http://wiki.ros.org/Nodes)
- [ROS topics](http://wiki.ros.org/Topics)
- [ROS workspaces](http://wiki.ros.org/catkin/workspaces)
- [ROS packages](http://wiki.ros.org/Packages)
- [ROS graph](http://wiki.ros.org/rqt_graph)
- [ROS transforms](http://wiki.ros.org/tf)
- [ROS commands](http://wiki.ros.org/ROS/CommandLineTools)
- [Conventions used in ROS](https://www.ros.org/reps/rep-0103.html)

## Simulation ##
- [Gazebo](http://gazebosim.org/tutorials)
- [RViz](http://wiki.ros.org/rviz)
  - RViz: [[Custom RViz Configuration]]
- [URDF](http://wiki.ros.org/urdf/Tutorials)
  - Robot Description: [Understanding what is needed for Simulating Caffeine](KJ's wiki)
  - [[Publishing the TF Tree]]
- Gazebo: [Importing CAD models](TODO)
- Gazebo: [Plugins](http://gazebosim.org/tutorials?tut=ros_gzplugins)
- Gazebo: [World Creation](http://gazebosim.org/tutorials?cat=build_world)

## Navigation ##
- [What is Odometry](Erick's wiki page)
  - Fusing odometry: [robot_localization](http://docs.ros.org/melodic/api/robot_localization/html/index.html)
- [Navigation Stack](http://wiki.ros.org/navigation)
  - [Occupancy Grid](http://docs.ros.org/melodic/api/nav_msgs/html/msg/OccupancyGrid.html)
- [RTAB Map](http://wiki.ros.org/rtabmap_ros)
- (Optional) [AMCL](Michael's wiki page)