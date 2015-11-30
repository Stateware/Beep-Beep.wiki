## Overview
The Build View is the section of the Beep Beep project that allows the user to construct traffic networks that can be simulated in the Simulator View. This view is constructed as a Unity3D Scene called [BuildViewScene](https://github.com/Stateware/Beep-Beep/blob/master/Assets/BuildViewScene.unity). It is initially loaded as a mostly empty scene containing the Inspector, the Workflow Controller, the Error Display. Using the inspector, the user can spawn nodes, create links. These components are the core of the Build View.

The inspector is the UI on the right side of the screen. This is the largest control menu in Build View, and is expected to be the menu most used. It contains a button labeled "Node" to spawn a node, and a button labeled "Link" to create a link. The UI elements below the Node button activates when nodes have been selected, which allows the user to edit properties of the selected nodes. The same pattern applies to the link menu, which is only active where there exists two nodes selected that contain a link.

## Requirements of Build View
TBW

## Elements of Build View
The main building blocks of the build view are the Node and Link. This allows for a simple building space which still allows for the creation of a complex traffic system. 

### Node
Nodes represent an area of a traffic system where an action can occur. This action could be a traffic light, a stop sign, a change in the speed limit, a source of cars, a destination for car, et. cetera. This makes the node a very powerful component of the Build View. Nodes are created via clicking the Node button in inspector view and once clicked, can be modified using the inspector view. 

The following are attributes of a node:
- Id
- Is Source?
- Is Sink?
- Behavior (i.e. Stop Light, Stop Sign, or none)

### Link
Links represent connections between two nodes, mainly a street or a road. A link can only be created if two or more nodes are selected and the "Link" button. Currently, this will generate a one lane uni-directional link (with an arrow indicating the direction). 

The following are attributes of a link:
- Number of lanes
- Direction
- Source, Destination 

## Inspector View
TODO

## Other Features
These are other key features that are implemented in Build View. 

### Canvas Movement and Zooming
TODO

### Background Selection 
In the upper left hand corner of the Build View, there is the ability for the user to select an image to be set as the background of the Build View and Sim View. This is for the use case of a user trying to mimic an already existing traffic system and wanting to see the real world applications of the simulation. If no background is chosen, the background of the Build View will remain black and the background of the Sim View will remain white to provide a clean (yet discernible) UI. 

## C# Files
### BuildViewBackground.cs
### BuildViewLink.cs
### BuildViewNode.cs
### BuildViewSelectionHandler.cs
### Compiler.cs
This file contains the workings for the Compiler (more on the compiler in the Compiler Section)

### ErrorView.cs
### FileBrowser.cs
### GUILayoutx.cs
### ImageFileFinder.cs
### Link.cs
### Node.cs

## Backlog Tasks
The following are tasks that Team Beep Beep will like to implement in the future.

### Anchoring Nodes
We would like to have a button, most likely in the inspector view when a node is selected, that would allow the user to essentially pin nodes to their current position (so they do not accidentally move it later, potentially allowing for error in the system). A user can also un-anchor a node to allow them to move around the canvas once more.

### Undo and Redo Button
Like any text editor or building software, we would like the ability to have an undo and redo function to the building aspect of Beep Beep to have a more well-rounded experience.

### Listing in Inspector View (for order of direction)
When a user clicks a number of nodes or a link, the inspector view should list the Ids of the nodes in the order they were selected (or in the case of a link, the order of source to destination if a unidirectional road). This would help a user either determine the current direction or the new direction if a link should be added between nodes. This would also further help a user know the Id number of the nodes.

### Fully Fleshed Out Settings View
Currently, there is not a settings menu for Beep Beep. In the future, we would like a more fleshed out settings window for both Build View and Sim View. In such menu should be the background propagation setting along with other features (for example, the ability to save your current system or load a system).

### User Walkthrough 
While many features of our UI are intuitive, we would like to have an FAQ or help page for new users in order to cut down on time taken to learn how to use our system. This could potentially be added to the settings page or a button at the top of the screen.

### Tab Button for Switching Directions of Links
We would like to have a key shortcut (tab) for the user to cycle through directions for a selected link (or selected nodes). This would allow for a faster traffic system creation. 