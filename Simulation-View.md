## Overview
The Simulation View, or Sim View, is the last step in the process of Beep Beep. This view is constructed as a Unity3D Scene called [SimViewScene](https://github.com/Stateware/Beep-Beep/blob/master/Assets/SimViewScene.unity).  Within the Sim View, Car models will generate on the already defined traffic system (built and compiled by the user in the Build View) and behave according to predefined parameters. This behavior includes reaching a predefined destination, reacting to other cars, reacting to traffic lights and stop signs, acceleration/deceleration, and lane changing.

## Requirements of Sim View
The Sim View must:
* Simulate the traffic in accordance to the previously built traffic system
* Have Cars spawn and de-spawn based on their source and destination
* Have Car react appropriately to the road, other cars, traffic lights, and stop signs

## Elements of Sim View
### Action Points


### Roads


### Cars
For the models on how a car should respond to certain elements, such as other cars, see the docs folder of the coding repository. 

## C# Files
### ActionPointController.cs
### CarSpawn.cs
### RoadController.cs
### SimViewCar.cs
### SimViewRoad.cs
### SimViewRoadOne.cs
### SimViewRoadTwo.cs
### SimViewRoadThree.cs
### SimViewRoadFour.cs

## Backlog Tasks
The following are features that Team Beep Beep would like to implement in the future.

### Lane Changing 
We would like to implement car lane changing in the future, as described in the models in our docs file. This would allow cars to make the appropriate decisions as to whether a car should change lanes at any given moment.  

### Timer for Sim View (and Ability to Pause and Play the Simulation)
We would like to implement a timer in Sim View that would allow the user to see the simulated time span. Along with this, there should also be the ability to pause and replay the simulation, which would also be reflected in the timer and the overall "time" of the simulation.

### Ability to Fast-forward Simulation
Adding to the previous task, we would like to have the ability to fast-forward a simulation in the case that a user would mainly like to see the long term effects of a traffic system or to reach a specific part of the simulation. 

### Ability to Rewind/Replay Simulation
Adding to the previous task, we would like to have the ability to rewind or replay a simulation in the case that a user wishes to review the simulation or play again in the hopes of a different outcome.  In the same vein, there should also be an ability to stop/force stop the current simulation. 

### Ability to Manipulate certain elements in Simulation
In the future, we would like to implement the ability to change certain attributes of an action point or road before or during the simulation. This could allow the user to do some split second changes to have a better (or worse) traffic system. These modifications would not include the ability to move, add, or delete action points or roads. 

### Run-time Statistics about Simulation
We would like to have an end screen implemented after a simulation has effectively been completed or the simulation was stopped. This end screen should show statistics about how many cars went through x action point, the total number of cars able to reach their destination, mean car speed, and many other facts. These could be of use to researchers as well as fun/informational to casual users (and could have ties to the future gamification of the software). 