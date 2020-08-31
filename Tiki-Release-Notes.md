# Tika Verson .01 Release Notes

## Setting Expectations
The Tika release is a very early Pre-Alpha build.  It's job is to test out the basic ideas behind features.  The three things I what to test in this build are

1. Network Connectivity and Shared State - Does everyone see the same things?
1. Movement - are the different movement options generally working for people?
1. Camera - do the camera options work for people?

It is about as rough as you can have for a release and still have people test is.  War Room's current roadmap has another year of work at least before Beta, just to give an idea of how early this build is.  Though Tika represents over 300+ hours of work so far and so I am proud to show off what I have been working on, even if its not pretty.


## Keyboard Bindings

### Camera Controls

| Key | Function                   | Notes |
| ----|----------------------------|--------------|
| 1   | First Person Camera        | |
| 2   | Third Person Camera        | |
| 3   | Deep Camera                | |
| 4   | Iso Camera                 | |
| 5   | Top Down Camera            | |

### Forward Camera View (1st Person camera, 3rd Person Camera, Deep Camera)

| Key | Function                   | Notes |
| ----|----------------------------|--------------| 
| W   | Move 1 Square Forward      | Forward relative to direction facing | 
| A   | Move 1 Square Left         |  |
| D   | Move 1 Square Right        |  |
| S   | Move 1 Square Back         |  |
| Q   | Rotate player Left                |  |
| E   | Rotate player Right               |  |
| T   | Target                     | Enter Target Mode  |
| M1  | Rotate Camera              | Hold Right Mouse to rotate camera independent of direction facing|
| G   | Grid Overlay Toggle        | Toggle an Overlay Grid 10m x 10m |


### Overhead View (Iso Camera, Top Down Camera)

| Key | Function                   | Notes |
| ----|----------------------------|--------------|
| W   | Pan Camera Forward         | | 
| A   | Pan Camera Left            |Clamped to 15m left of player  |
| D   | Pan Camera Right           |Clamped to 15m right of player  |
| S   | Pan Camera Back            |  |
| Q   | Rotate Camera Left                | 90 degree rotation |
| E   | Rotate Camera Right               | 90 degree rotation |
| Z   | Zoom Camera In                | 90 degree rotation |
| X   | Zoom Camera Out               | 90 degree rotation |
| Y   | Toggle Waypoint Mode       | Toggle a Waypoint setter cursor |
| H   | Toggle Click To Move Mode  | Toggle a Click To Move cursor |
| V   | Toggle Pathways Overlay    | Show a pathway to the cursor or waypoint|
| B   | Toggle Distances Overlay   | Show the distance from player to cursor and waypoint|
| G   | Toggle Grid Overlay        | Toggle an Overlay Grid 10m x 10m |


## Movement

### Key Movements

WASD movement always move the player/token relative to the direction facing.  Use QE to change the facing direction.  At this time, Key Movements **cannot** be used to move up and down stairs.  Use Click To Move for elevation changes.

### Click to Move

In Overhead View, use the [H] button to enter Click to Move mode.  Once clicked, you cannot alter a movement at this time.  Click To Move can be used to change elevation, such as stairs.


## Modes and Overlays

### Target Mode
_Forward View Only_

When in Target mode, the player can select a Token to add to their family.  In this release, only one token in a family is supported.  In future releases we will support up to 24.  Once selected, your player will have authority over the token and can move them

| Key | Function                   | Notes |
| ----|----------------------------|--------------|
| T   | Toggle Mode on or off      | | 
| M0   | Select at Token           | Left Mouse button to select a token to add to family | 

### Waypoint Mode
_Overhead Mode Only_

When in Waypoint Mode, the player can place a Waypoint marker in Game Space for them and others to see.  In this release, only one Waypoint is supported.  In future releases we will support up to 8.  Once placed, you can use the waypoint to move to, to measure distance, and to set a path.

| Key | Function                   | Notes |
| ----|----------------------------|--------------|
| Y   | Toggle Mode on or off      |  | 
| M0   | Place a Waypoint           |  | 
| M1  | Remove current Waypoint     |  |

### Click to Move Mode
_Overhead Mode Only_

When in Click to Move mode, the player can select a point in Game Space to move their player/token.  While moving, no additional Click to Move actions are heard.  

| Key | Function                   | Notes |
| ----|----------------------------|--------------|
| H   | Toggle Mode on or off      |  | 
| M0  | Move to Location           |  | 

### Pathway Overlay
_Overhead View Only_

While visible, the Pathway Overlay will show a line from the player to the waypoint, if exists, or to the cursor.

### Distance Overlay
_Overhead View Only_

While visible, the Distance Overlay will show the distance in meters to a waypoint, if exists, and to the cursor.

### Grid Overlay
_All Views_

While visible, the Grid Overlay will show a grid of 10m x 10m centered around the player.  This Grid will repaint after each move.  For this release the grid only supports a flat plane at the current level of the player, so it will clip into any walkable surfaces at an up angle.