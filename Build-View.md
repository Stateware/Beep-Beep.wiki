## Overview
The Build View is the section of the Beep Beep project that allows the user to construct traffic networks that can be simulated in the Simulator View. This view is constructed as a Unity3D Scene called [BuildViewScene](https://github.com/Stateware/Beep-Beep/blob/master/Assets/BuildViewScene.unity). It is initially loaded as a mostly empty scene containing the Inspector, the Workflow Controller, the Error Display. Using the inspector, the user can spawn nodes, create links. These components are the core of the Build View.

The inspector is the UI on the right side of the screen. This is the largest control menu in Build View, and is expected to be the menu most used. It contains a button labeled "Node" to spawn a node, and a button labeled "Link" to create a link. The UI elements below the Node button activates when nodes have been selected, which allows the user to edit properties of the selected nodes. The same pattern applies to the link menu, which is only active where there exists two nodes selected that contain a link.

## Elements of Build View
### Node

### Link