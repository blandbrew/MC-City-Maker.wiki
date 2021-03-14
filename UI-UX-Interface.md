At its core the UI/UX interface attempts to place the user into a system with minimal understanding but the ability to create complex cites.

Achieving this is not easy and the system will need to under go numerous tweaks as iterations develop.  The original design was developed in WinForms which was significantly lacking for UI/UX, so the design decision was made to implement the system in DotNet 5.0 WPF, with the potential to transition to Microsoft's new multiple platform  for UI MAUI sometime in 2022.


## Primary Space 

The primary space for the MC City Generator displays when the application is started.  

There are 3 main options for users:
* Selection
* Place Entity
* Delete

## Selection
The select tool allows users to select grid squares to be edited. 

Enabled Requirements: Square placed within the container
Disabled - when there are no squares placed within the container.
Drag and Select disabled

## Place
The place entity tool places squares onto the grid container.

Enabled always
drag and place enabled

Grid square default settings will be 1x1 zone square.  Users can modify grid squares prior to placement in the editing panel.

When using drag and place, the default placement will be used only.

## Delete
Enabled Requirements: Square placed within the container
Disabled - when there are no squares placed within the container.
Drag and delete enabled

Users can click on this and use the drag and delete capability.  Users will receive a warning prior to deleting all the squares and will be able to Undo the action





