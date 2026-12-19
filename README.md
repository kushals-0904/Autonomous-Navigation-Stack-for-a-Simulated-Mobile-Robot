# ROSBot 3 Nav2 Simulation — Autonomous Navigation in Gazebo

## Overview
This project implements autonomous navigation for a Husarion ROSBot 3 in a Gazebo simulation environment using the ROS 2 Navigation2 (Nav2) stack. It was developed as part of an advanced ROS 2 assessment (EL4ROS) and demonstrates extending basic ROS 2 skills to a full navigation pipeline.

## Features
- **Gazebo Digital Twin**: ROSBot 3 spawned in a custom simulation world with simulated LiDAR and odometry
- **Nav2 Integration**: Full navigation stack with behavior trees, global/local costmaps, and path planning
- **AMCL Localization**: Particle-filter-based localization using simulated laser scan data
- **Custom Python Action Client**: Programmatic goal dispatch via `NavigateToPose` action (not just RViz clicks)
- **Debugging & Tuning**: Costmap parameter tuning (inflation radius, robot radius) documented with before/after results

## Tech Stack
- ROS 2 Humble
- Nav2 (`navigation2`, `nav2_bringup`)
- Gazebo (via `rosbot_gazebo` simulation launch)
- Python (`rclpy`, `nav2_msgs`, `geometry_msgs`)

## Project Structure
