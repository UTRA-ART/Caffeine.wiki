**Written by:** [Erick Mejia Uzeda](https://github.com/erickmu1)

Navigation is a process which involves motion tracking, environment mapping and path planning. This problem is well studied in robotics and ROS has a variety of packages that aid in navigation. The goal of this wiki is to introduce you to 2 packages that we will use to accomplish this: [`robot_localization`](http://docs.ros.org/melodic/api/robot_localization/html/index.html) (Localization) and [`navigation_stack`](http://wiki.ros.org/navigation/Tutorials/RobotSetup)(Navigation). The topics covered are:
- Localization
  - Computing the odom frame
  - Computing the map frame
  - Computing the utm frame
- Navigation Stack

# Localization #

## Computing the odom frame ##

[what is odom frame?]

[how should we configure ekf_local?]

## Computing the map frame ##

[what is map frame?]

[how should we configure ekf_global?]

## Computing the utm frame ##

[what is the utm frame?]

[how do we configure navsat_node?]

# Navigation Stack #

[what is the navigation stack and how it works (very high level)]

![Navigation Stack Overview](http://wiki.ros.org/navigation/Tutorials/RobotSetup?action=AttachFile&do=get&target=overview_tf_small.png)

[what configuration files are needed and point to "Understand the Navigation Stack wiki"]

# Workflow #

In theory one can work on Localization and Navigation in parallel in simulation if we had an odometry source which faithfully reports the robot's *world position*. Otherwise, **Autonomous Navigation** is done in two big steps: first perform odometry fusion which will publish the odom, map and utm frames; second connect the navigation stack. Here is my suggested approach:

[how to set-up localization]

[how to set-up the nav stack]