# HiveMind

The HiveMind is the firmware that runs on the HiveBoard, but can be run on Linux with ROS, which allows testing in simulation.
The HiveMind has multiple role in the swarm.
* It runs the [BBVM (BittyBuzz Virtual Machine)](https://github.com/MISTLab/BittyBuzz), which executes the user code that defines the behavior of the Swarm.
* It allows communication between the host robot, the BBVM and the rest of the Swarm
    * Routes the messages from one component to another
* Provides an API for the host robot. The API allows:
  * Get the list of robots currently in the whole swarm network (WIP)
  * Get the current neighbors
  * Get information on a neighbor such as distance, angle and if the neighbor is in line of sight (LOS)
  * Send bytes to another robot in the swarm
  * Call a function of another robot in the swarm
  * Call a buzz function of a BBVM in the swarm
  
  
## Buzz

(Buzz)[https://github.com/MISTLab/Buzz] is a programming language made for a swarm made of heterogenous robots. Buzz code is compiled to byte code, which then runs in the Buzz Virtual Machine (BVM) which executes the bytecode. 
All robots in the swarm will then run the same byte code. Buzz provides mutilple way to manage the swarm of robot.
You can learn more about buzz (here)[https://the.swarming.buzz/wiki/doku.php?id=start].

### BittyBuzz
Since the BVM was mostly made to run on Linux, another implementation was necessary to run on MCU. A smaller and lighter virtual machine.
This virtual machine is called (BittyBuzz)[https://github.com/MISTLab/BittyBuzz] and runs the BittyBuzz Virtual Machine (BBVM).
The BittyBuzz virtual machine has some limitation. Here are the most important
* Floating points are actually fixed point on 16 bits.
* Strings are actually simply string id. This removes the need to store the string itself
  * This prevent all string manipulation or dynamic creation
