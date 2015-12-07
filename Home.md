Welcome to the Beep-Beep wiki! 

This wiki contains important documentation in regards to Beep Beep--its creation, development, and design. 

###What is Beep Beep?

Beep Beep is a traffic system creator and simulator designed for the class STATEWARE (Students Taking Advantage of Their Education While Advancing Research Efforts) in conjunction with Vikash Gayah--a Civil Engineering Professor at the Pennsylvania State University. 

Beep Beep consists of three main elements: **the Build View**, **the Compiler**, and **the Sim View.** These elements are further elaborated on in other pages in this Wiki.

With this workflow a user can create a traffic system, ensure that it is a valid and connected traffic system, and see how cars will react in said system. 

## **The Build View:**
The build view is where the users can build the traffic network by assigning links and nodes to desired place of the network. 
***

For links, the user will be able to spawn a link between two selected nodes with the direction from first selected to the second selected node. The links will also show the direction in repetitive arrows indicating the direction. In order to adjust the links, the user will be able to click on the link and hold to move the link to desired place on the screen along with the nodes attached. 

For nodes ...

## **The Compiler:**

## **The Sim View:**
The sim view is basically where the simulation happens with built roads, intersections and cars moving on the screen for research. At this stage, users will not have the ability to move around the roads anymore.
***


The roads are built with a designated road controller that takes all the links from the build view and add components of roads to the original links. This task is accomplished by a polymorphism class of road hierarchy with roads of different kinds to avoid redundancy of coding. Roads with different numbers of lanes will have different appearances in the sim view for better illustration purpose.

The cars currently run in the pre-defined path of vectors on the screen which are supposed to be assigned by the compiler. 

