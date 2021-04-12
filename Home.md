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

[Buzz](https://github.com/MISTLab/Buzz) is a programming language made for a swarm made of heterogenous robots. Buzz code is compiled to byte code, which then runs in the Buzz Virtual Machine (BVM) which executes the bytecode. 
All robots in the swarm will then run the same byte code. Buzz provides mutilple way to manage the swarm of robot.
You can learn more about buzz (here)[https://the.swarming.buzz/wiki/doku.php?id=start].

### BittyBuzz
Since the BVM was mostly made to run on Linux, another implementation was necessary to run on MCU. A smaller and lighter virtual machine.
This virtual machine is called [BittyBuzz](https://github.com/MISTLab/BittyBuzz) and runs the BittyBuzz Virtual Machine (BBVM).
The BittyBuzz virtual machine has some limitation. Here are the most important
* Floating points are actually fixed point on 16 bits.
* Strings are actually simply string id. This removes the need to store the string itself
  * This prevent all string manipulation or dynamic creation of strings.
* The swarmlist broadcast is not available on the BBZVM for now.

#### Added functionalities to the BBZVM
Some functionalities were added to the BBZVM on the HiveMind.

##### Strings
On compilation, the strings in the script are stored on the program data, this allows to log with actual strings and call remote functions by name instead of only having the ID and registering function by it's name.

##### Functions
Some functions were added to the BBVM, you can use those functions in your buzz scripts. You can get the list of the functions [here](https://swarmus.github.io/HiveMind/namespaceBittyBuzzUserFunctions.html).

To interact with the host, you will mostly use `call_host_function(id, "move", {.0 = 42, .1 = 42});`. Note that using the `id` variable is the local id, thus calling the local host robot.

##### Examples
Here are some buzz script example:
###### Hexagone
Here is an example script provided in the buzz repo (here)[https://github.com/MISTLab/Buzz/blob/master/src/testing/testhexagon.bzz]
```js
 44 lines (36 sloc) 1021 Bytes
# We need this for 2D vectors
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
###### Basic follow the leader
A basic follow the leader, note that the robot may collide with each other. It's definitely not ideal code, but shows most features that the HiveMind provides.
NOT TESTS
```js
// Only used for type
INT_TYPE = 0;

// Callback to set leader from remote (i.e. android app)
function set_leader(leader_id){
  stig.set("leader", leader_id);
}

function init() {
  stig = stigmergy.create(0);

  var args_description = {
    .0 = {.leader_id=INT_TYPE},
  };
  register_closure("setLeader", set_leader, args_description, nil); // Registering the function

  // Every time the leader moves, go to it's position, minus 0.5m
  neighbors.listen("leader_move",
    function(str, value, robot_id){
      var neighbor = neighbors.get(robot_id);
      var x = neighbor.distance * math.cos(neighbor.azimuth) - 0.5;
      var y = neighbor.distance * math.sin(neighbor.azimuth) - 0.5;
      call_host_function(id, "moveBy", {.0 = x, .1 = y}); // Call moveby on the host.
    }
  )
}

function step() {
  var leader_id = stig.get("leader");
  log("Current leader", leader_id);

  // If the robot is the leader, move of 1m in x and y
  if(leader_id == id){
    call_host_function(id, "moveBy", {.0 = 1, .1 = 1});
    neighbors.broadcast("leader_move", nil);
  }
}

```
