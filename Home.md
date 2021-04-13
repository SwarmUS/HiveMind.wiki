# HiveMind

The HiveMind(HM) is the firmware that runs on the HiveBoard, but can run on Linux with ROS, which allows testing in simulation. The HiveMind is connected to a host robot and can call functions on the host robot. The host robot only provides some functionalities and should not have any swarm related decision. Once connected, the HiveMind will coordinate the swarm and use the calls provided by the robot to interact with the physical world. For example, the HiveMind could request the robot to move to an x,y position, relative to its current position, thus the "moveBy" function will be called on the host. So in a swarm composed of 5 robots, 5 different HiveMind will be connected to those robots.

The HiveMind has multiple role in the swarm.
* It runs the [BBVM (BittyBuzz Virtual Machine)](https://github.com/MISTLab/BittyBuzz), which executes the user code that defines the behavior of the Swarm.
* It allows communication between the host robot, the BBVM and the rest of the Swarm
    * Routes the messages from one component to another
    * Another component to actually send the message to another HiveMind is needed, see (HiveConnect)[https://github.com/SwarmUS/HiveConnect]
* Provides an API for the host robot. The API allows:
  * Get the list of robots currently in the whole swarm network 
  * Get the current neighbors of the robot
  * Get information on a neighbor such as distance, angle and if the neighbor is in the line of sight (LOS)
  * Send bytes to another robot in the swarm
  * Call a function of another robot in the swarm
  * Call a buzz function of a BBVM in the swarm
  

The HiveMind makes uses of function calls as way to interact with different components and those functions are called by name. As a user, you define the functions and uses them in the buzz script and in the host. The functions are registered with a description of it arguments (name and type) and a callback (the actual function), it is then possible to call this function from another component in the swarm. Those functions calls does not have return values, so instead it's possible to call another function and the "return value" will be an argument of the function call. 


For example: The buzz script calls `getStatus()` on it's local host, the host could then call `returnGetStatus(status)`, the buzz script would have a registered `returnGetStatus` function and could obtain the return value this way. This makes sure all messages are treated as event and nothing is blocking.


Here the "user" means someone either someone that wants to implement swarm behavior, or someone that implement the code for a robot to be a host for the HiveMind. The swarm behavior will mostly write buzz script, while the host robot will implement the required interface to communicate with the HiveMind.

## Host

The HiveMind needs to communicate with the host, generally via TCP or USB. The communication is done with Google's Protocol Buffer, you can find the definition of the Protocol buffer in the [Pheromone repo](https://github.com/SwarmUS/Pheromones). Note that for every repeated field, there is a limit that you can send, which is configurable at configure time with CMake, see [here] (https://github.com/SwarmUS/Pheromones/blob/master/src/proto/message.options.in), but will increase the ram usage. 


The HiveMind can send message to the host and vice-versa. One can send a Request and the other will respond with a Response message.
Note that this doesn't mean if you send a Request to the HiveMind, the next message will necessarily be the Response you just requested, you should treat messages as event and handle them accordingly, not as an atomic transaction.
Only the Request and Response messages (and those composed in it) are for the user (you), the others are internal messages for swarm functionalities. 


To be a host you need to implement all the functionalities in the Request and Response messages, since this can be time consuming, a C++ implementation is already provided [here](https://github.com/SwarmUS/HiveMindBridge). Then you can register the available function on the host and you should be good to go.
If your host is not using C++, you can explore the code and the API to get an example of how it can be implemented.


The host can also request information on the swarm (neighbors, swarmlist, distance of a neighbor, etc). Most of the swarm decisions should be done via buzz, but some can require more computing power, which should be done on the host.

### API

Here is a description of the Messages

#### Request and Response
Requests and Reponses available for the user.

##### GenericResponse
A generic response, can be used to indicate success or failure, the details field can be used to log on the other side. When there is no payload on a request, a GenericResponse is used as an ACK.

##### UserCall
Regroup multiple messages. All UserCall can be to/from Buzz or the host.

###### FunctionCall
Used to call a function to a host or buzz script. The function name needs to match the one that was registered, the number of arguments and their types needs to match.

###### FunctionListLength
Used to get the total number of registered functions. See [FunctionDescription](#FunctionDescription)

###### FunctionDescription
To obtain the description of a function, such as its name, number of arguments, arguments name and the arguments types. Note that you access function description by list index, which starts at 0. So if the function list length is 5, the valid list indexes are [0,1,2,3,4].

##### HiveMindHostAPI
API that the HiveMind expose to the host, this includes an API for the interlocalisation, bytes and swarmlist


###### Bytes
A request used to send bytes, ACK with a generic response. Note that each Bytes message is a packet of a bigger payload, you can reassemble the total packet with the packet id, packet no and if it's the last packet. You need to concatenate the data to get the original byte stream.

###### Neighbor
Get the information on a particular neighbor (distance, orientation, line of sight).

###### NieghborsList
Get a list of id with the current neighbors, note that you only get their id, you need to make a [Neighbor Request](#Neighbor) to obtain the data.

###### SwarmList 
WIP

### Greeting
First message sent to the HiveMind needs to be a greet (can be with garbage value). The HiveMind will reply with a Greet with its ID, allowing the host to know it's Id in the swarm, which is required to make requests in the swarm. Should be the first thing to send on connection.

### NetworkAPI
Internal message to manage connections with other members in the swarm. Not relevant to the user.

#### IpDiscovery
Used to discover new IP addresses in the network.

### InterlocAPI
Messages to internal to the interlocalisation. You can calibrate your setup using the [CalibrationMessage](#CalibrationMessage) You can use [PythonTool](https://github.com/SwarmUS/PythonTool/tree/master) which is a small wrapper in python, allowing the calibration for the interlocalisation.

#### CalibrationMessage
Used for calibration of the physical setup for the interlocalisation.

##### SetCalibrationDistance
Set the calibration distance.

##### StartCalibration
Starts the calibration.

##### StopCalibration
Stops the calibration

##### CalibrationEnded
ACK on the ending of the calibration

### BuzzMessage
Internal message to buzz to share data between the virtual machines in the swarm.


## Buzz

[Buzz](https://github.com/MISTLab/Buzz) is a programming language made by [MISTLAB](https://mistlab.ca/) for a swarm made of heterogeneous robots.
Buzz code is compiled to byte code, which then runs on the Buzz Virtual Machine (BVM) which executes the bytecode. 
All robots in the swarm will then run the same byte code. Buzz provides multiple way to manage the swarm of robot.
You can learn more about buzz (here)[https://the.swarming.buzz/wiki/doku.php?id=start].

  
Since the BVM was designed to run on Linux, another implementation was necessary to run on an MCU. A smaller and lighter virtual machine.
This virtual machine is called [BittyBuzz](https://github.com/MISTLab/BittyBuzz) and runs the BittyBuzz Virtual Machine (BBVM).
The BittyBuzz virtual machine has some limitation. Here are the most important:
* Floating points are actually fixed point on 16 bits.
* Strings are actually simply string id. This removes the need to store the string itself
  * This prevent all string manipulation or dynamic creation of strings.
* The swarmlist broadcast is not available on the BBZVM for now.


In this implementation, if you use (HiveConnect)[https://github.com/SwarmUS/HiveConnect] to send messages in the swarm, the neighbors broadcast message will have a different range than the actual neighbor list. So it's possible to broadcast a message to a neighbor that is not in your neighbor when a foreach, map or reduce is applied. 

### Added functionalities to the BBZVM
Some functionalities were added to the BBZVM on the HiveMind.

#### Strings
On compilation, the strings in the script are stored in the program data, this allows to log with actual strings and call remote functions by name instead of only having the ID and registering function by its name. String manipulation is still impossible.

#### Functions
Some functions were added to the BBVM, you can use those functions in your buzz scripts. You can get the list of the functions [here](https://swarmus.github.io/HiveMind/namespaceBittyBuzzUserFunctions.html).

To interact with the host, you will mostly use `call_host_function(id, "move", {.0 = 42, .1 = 42});`. Note that using the `id` variable is the local id, thus calling the localhost robot. It is still possible to call a remote host function, just change the id with the robot you want to call. Note that only int and float can be used as arguments, string, tables and closures are not supported.

#### Examples
Here are some buzz script examples.

##### Hexagone
Here is an example script provided in the buzz repo (here)[https://github.com/MISTLab/Buzz/blob/master/src/testing/testhexagon.bzz]. The goto was replace with a call_host_function

```js
// We need this for 2D vectors
include "vec2.bzz"

// Lennard-Jones parameters
TARGET     = 283.0
EPSILON    = 150.0

// Lennard-Jones interaction magnitude
function lj_magnitude(dist, target, epsilon) {
  return -(epsilon / dist) * ((target / dist)^4 - (target / dist)^2)
}

// Neighbor data to LJ interaction vector
function lj_vector(rid, data) {
  return math.vec2.newp(lj_magnitude(data.distance, TARGET, EPSILON), data.azimuth)
}

// Accumulator of neighbor LJ interactions
function lj_sum(rid, data, accum) {
  return math.vec2.add(data, accum)
}

// Calculates and actuates the flocking interaction
function hexagon() {
  // Calculate accumulator
  var accum = neighbors.map(lj_vector).reduce(lj_sum, math.vec2.new(0.0, 0.0))
  if(neighbors.count() > 0)
    math.vec2.scale(accum, 1.0 / neighbors.count())
  // Move according to vector
  call_host_function(id, "goto", {.0 = accum.x, .1 = accum.y});
}

// Executed at init time
function init() {
}

// Executed every time step
function step() {
  hexagon()
}
```
##### Basic follow the leader
A basic very follow the leader, note that the robot may collide with each other.
The code is definitely not optimal, but shows almost all features that the HiveMind provides.

```js
// Only used for type
INT_TYPE = 0;

// Callback to set leader from remote (i.e. android app)
function set_leader(leader_id){
  stig.set("leader", leader_id);
}

function init() {
  stig = stigmergy.create(0); // Create the stigmergy

  // Description of the arg of the set_leader function
  var args_description = {
    .0 = {.leader_id=INT_TYPE},
  };
  register_closure("setLeader", set_leader, args_description, nil); // Registering the function

  // Every time the leader moves, go to it's position, minus 0.5m. 
  // This is a very basic behavior.
  neighbors.listen("leader_move",
    function(str, value, robot_id){
      var neighbor = neighbors.get(robot_id); // Note that the broadcast and neighbor don't have the same range, here we assume that both are in range
      var x = neighbor.distance * math.cos(neighbor.azimuth) - 0.5;
      var y = neighbor.distance * math.sin(neighbor.azimuth) - 0.5;
      call_host_function(id, "moveBy", {.0 = x, .1 = y}); // Call moveby on the host.
    }
  )
}

function step() {
  var leader_id = stig.get("leader"); // Get the current leader 
  log("Current leader", leader_id); // Logging

  // If the robot is the leader, move of 1m in x and y
  if(leader_id == id){
    call_host_function(id, "moveBy", {.0 = 1, .1 = 1}); // Call the moveby function on the host robot
    neighbors.broadcast("leader_move", id); // Publish on leader_move
  }
}

```
