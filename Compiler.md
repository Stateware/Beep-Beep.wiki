## Overview
The compiler is a non-scene element which detects any errors in the current traffic system. If there are errors, the compiler will display said errors in the Build Views error scene and highlight any offending node(s). However, if the compiler does not detect any errors with the current traffic system as it is, it will start the process of repackaging Nodes into Action Points, repackaging Links into Roads, and moving the scene to the Sim View Scene. 

To activate the compiler, and the move to the Simulation View, a user only has to press the play button on the upper left hand corner of the Build View.  

## Requirements of the Compiler

## Components of the Compiler
### Initialization
- Called by the compiler button in the game world
- Calls error checking and gameobject conversion 

### Converting buildview gameobjects to simview gameobjects
- Fetching of Nodes and Links
- Remove buildview components and add a controller component. The controller is responsible for adding simview components set by the user.
- Change the gameobject's name

### Error Checking
- Fetches all nodes
- Determine if nodes are all connected to at least one link
- Changes disconnected node's sprite component

## C# Files
### Compiler.cs

## Backlog Tasks