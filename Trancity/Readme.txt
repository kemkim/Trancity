# Read Me!

## 0) Installation and Launch

Installation is performed by extracting the contents of the archive to any convenient location.

**Please note:** Running the game directly from the archive may result in unpredictable errors!

Minimum system requirements:
• Windows XP or later;
• .NET Framework: 2.0 (Windows XP only) or 3.5 SP1 (newer Windows versions);
• Latest DirectX 9.0c (June 2010);
• SlimDX Runtime for .NET 2.0 (available here: https://code.google.com/archive/p/slimdx/downloads);

Required files for launching the game:
DotR.dll, DotR.pdb, SlimDX.dll (optional).

## 1) General Controls

The English names of the keys are used below. The controls shown in parentheses are the old control scheme, available in the separate Trancity_oldCont.exe version.

You can rotate and move the camera (relative to a vehicle or the ground).

Moving the mouse rotates the camera. Moving the mouse while holding the left mouse button moves the camera horizontally.

Scrolling the mouse wheel moves the camera up and down.

The right mouse button detaches the camera from a vehicle or attaches it to one.

The camera can be attached to any vehicle.

To do this, approach the vehicle while in free camera mode and press the right mouse button.

Control will also be transferred to the selected vehicle.

To detach the camera from a vehicle, press F9 or move more than 200 metres away.

Tab - Top-down view. In this mode, you can also move the camera by holding the left mouse button and moving the mouse, attach/detach the camera from a vehicle using the right mouse button, and zoom using the mouse wheel.

Turn vehicle on/off - Y.
Lower/raise the pantograph - T.

Power/drive position - W (↑).
Brake position - S (↓).
Reverse - Backspace (the drive position and speed must both be zero).

Coasting - Alt.
Centre the steering wheel - Space.

Parking brake - V (B).

Left turn signal - Q.
Right turn signal - E (W).
Hazard lights - O (E).

Doors:
G (S) - Driver's door.
H (D) - All other doors.

The number keys can also be used (keys 1 through 9).

Switch control mode:
L (A) - From automatic to semi-automatic.
M - From semi-automatic to manual.

## 2) Tram Controls

The tram is controlled using a controller.

Controller positions are changed using W and S, respectively.

Brake positions: TP, T4, T3, T2, T1.

Coasting position - 0.

Power positions: M, X1, X2, X3.

The direction of travel is changed using Backspace (only when the controller is switched off).

The tram has a pantograph, which can be raised and lowered using T.

When the pantograph is lowered, acceleration, electrodynamic braking and track switch operation are unavailable.

The tram also has several doors.

Open/close the first door - G (S).

Open/close the remaining doors - H (D).

Turn the tram on/off - Y.

The turn signals are operated using Q and E (W), respectively.

Hazard lights - O (E).

In addition to manual control, automatic control is available, allowing the tram to operate by itself.

L (A) switches automatic control on or off, while M switches to manual control.

In automatic mode, the tram follows its assigned route.

When passing track switches:
To pass a switch to the left, switch off the controller (position "0").

To pass a switch to the right, set the controller to position "M" (at the moment when the pantograph is beneath the grey control box).

Alternatively, if you accidentally switch a track switch in the wrong direction, you can stop beside it, open the driver's door and press Ctrl+A (Ctrl+←) or Ctrl+D (Ctrl+→) to operate the switch manually.

## 3) Joystick Controls

Joystick support is still in an intermediate state.

With button 5 released:
axis x, y - Rotate the camera.

With button 5 held:
axis x, y, Up/Down arrows - Move the camera.

rotation z - Change controller positions.

Button 1 - Open/close the driver's door.

Button 2 - Open/close the doors.

Button 3 - Lower/raise the pantograph.

Button 8 - Reverse.

Button 6 - Switch between automatic and manual control.

Button 9 - Attach/detach the camera from the tram.

Button 12 - Turn the tram on/off.

## 4) Trolleybus Controls

The trolleybus is controlled in the same way as the tram.

There are a few differences. The trolleybus is controlled using pedals.

The accelerator pedal corresponds to controller positions M, X1, X2 and X3. The brake pedal corresponds to positions T1 and T2.

Pressing the brake pedal further activates pneumatic braking (which also works when the trolleybus poles have come off the wires or are lowered).

The W (↑) and S (↓) keys change the pedal positions (controller positions and pneumatic braking).

The A (←) and D (→) keys turn the steering wheel.

Centre the steering wheel - Space.

Keys 1, 2 and 3 open the first, second and third doors, respectively (G (S) and H (D) also work).

When using a joystick, with buttons 5 and 7 released, axis X controls the steering wheel. The camera can be rotated by holding button 7.

The trolleybus poles are raised and lowered using T.

**Be careful!** If the poles cannot reach the overhead wire, they will come off and cannot be raised again.

If the trolleybus stops in this situation, it will not be able to move any further!

Also, avoid getting stuck at intersections.

When passing trolleybus switches:

At the moment of passing a switch to the right, release the accelerator (Alt) and do not press either pedal (controller position "0").

To pass a switch to the left, press the accelerator and pass through using the manoeuvring power position.

## 5) Bus Controls

**Automatic Transmission (AT) Mode:**

The transmission modes are changed using Z and X (buttons 7 and 8 on a joystick).

To shift into or out of N (Neutral), R (Reverse) or P (Park, equivalent to the parking brake), you must apply "Brake: 100" using the S key.

Available modes: P, R, N, D, 2, 1.

W (↑) and S (↓) change the pedal positions.

When using a joystick, the camera can be rotated by holding button 11.

**Manual Transmission (MT) Mode:**

The transmission modes are changed using Z and X (buttons 7 and 8 on a joystick).

Available gears: -, R, 1, 2, 3, 4, 5.

To shift into R (Reverse), the accelerator pedal must be released to 0%.

All other controls work in the same way as for the trolleybus.

If you notice any errors or inaccuracies in the controls for trams, trolleybuses or buses, please report them.

Many issues have already been identified, but have not yet been implemented or fixed.

## 6) Startup Settings

When launching the program, you can configure the following settings:

• **General Settings:**

	• Map. Maps are loaded from files and can be edited using the editor.

	• Starting Time.
	When selecting a starting time, the game displays how many trams, trolleybuses and buses are currently in service and how many are in the depot.
	Vehicles that have already returned to the depot and will not enter service again that day are not counted or loaded.

	• Switch trolleybus and tram switches to the left while under power (if disabled, switches are operated to the right while under power).

	• Language. The distribution includes two localisation files: Russian and English.

	• Start with Automatic Control.
	If enabled, your vehicle will initially be controlled automatically when the game starts. If disabled, it will be controlled manually.

	• Rotate Camera with Vehicle.
	If enabled, the camera rotates together with the vehicle. If disabled, the camera only follows the vehicle's position.

• **Player Settings.** Here you can configure each player's control device, rolling stock and starting route.

	If you have joysticks, you can create multiple players (the screen will be divided into several sections).

	• To start the game, enter something (a player name) in the input field and click the Add button.
	Select a player from the list to configure their control device, rolling stock and starting route.

	• Controls. Normally, only "Keyboard" is available here.
	If one or more joysticks are connected, the list will contain both Keyboard and the names of the joysticks.
	A joystick will only appear in the list if it was connected when the game was launched.

	• Rolling Stock. LM-68M is a four-axle tram car (Leningrad Motor Car).
	LVS-86 is a six-axle articulated tram car (Leningrad Articulated Car).
	"2 LM-68M" and "2 LVS-86" mean a train consisting of two cars.
	ZiU-682 and ZiU-683 are trolleybuses (Uritsky Plant).

	• Route and Schedule.
	When a schedule is selected, the vehicle appears at the location where it should be at the selected time.
	If "None" is selected, the vehicle appears at a random location (not necessarily on its route).
	Only routes matching the currently selected vehicle type are displayed in the route list (for trams, only tram routes, etc.).

• **DirectX Settings**

	• Screen Resolution and Device Type. Selecting "Configure" allows you to run the game in windowed mode or change the game's resolution.

	• Vertex Processing.

	• Curved Rail Quality.
	This affects the detail level of curved rails and roads (and the game's performance).
	At the minimum setting, curved rails consist of segments approximately 1/5 of the radius in length.
	At the maximum setting, they consist of segments approximately 1/20 of the radius in length.

	• Silent Mode.

	• Do Not Draw Text on Stop Signs.
	Normally, each stop sign displays a list of routes and their timetables (or service intervals), but this significantly increases loading time.

	• Do Not Capture Keyboard.
	In this mode, all standard keyboard shortcuts will work (for example, Print Screen).
	If the keyboard is captured, only Alt+Tab and Ctrl+Alt+Delete will work.

	• Do Not Capture Mouse. This can be useful in windowed mode when using a joystick (you can freely move the mouse pointer outside the game window).

	• Draw Skybox. A skybox is a textured sky.

## 7) Customising Models

	• Objects are stored in the Data\Objects directory.
	Each object (including traffic lights, signals and stops) is located in its own folder. The object model is described in the object.xml file.

	• Rolling stock is stored in the Data\Transport directory.
	Each rolling stock model has its own directory. The model is described in the model.xml file.

## 8) Version History

### Main changes in version 0.6.3.3.1:

• Added the ability to detach the camera from a vehicle using F9.
• Added manual transmission. For now, this is available as a separate bus type.
• Editor: Added the ability to undo changes using a keyboard shortcut.
• Editor: Overhead wires are now displayed in orange while being edited.
• Editor: Added a button that opens the new editor manual.
• Editor: Added the ability to take screenshots using F10, with unique filenames.
• Editor: Added preliminary features for future development: buttons for building overhead wires together with roads and rails, and a "Route with Autonomous Running" checkbox.
• Editor: Implemented 3D viewing mode, although camera rotation is still unreliable.
• Editor: Added the ability to calculate trolleybus routes with autonomous running.
• Editor: Cursor coordinates are now displayed in metres (kilometres are still used in editing modes).
• Editor: Wires, objects and roads can now be raised or lowered in increments of 0.1 metres.
• Editor: Added the ability to remove bugged wires using the mouse wheel button.
• AI vehicles can now use autonomous running, provided the trolleybus supports it.
• Battery discharge can now be configured:
<charge_consumption>0.20</charge_consumption>

### Main changes in version 0.6.3.3 (some changes made by Artemiy Danilin, Trollebas):

• Control keys have been changed and new ones have been added.
The old control scheme is also still available in a separate version.
The Readme has been updated - please read it before launching the game!

• Redesigned the game's startup settings window.
• Editor: Added a new "Undo" button to the top toolbar.
• Editor: Roads are now displayed correctly.
• Error messages translated into Russian.
• Roads are bright again to maintain compatibility with older roads from version 0.6.3.1.
• Added support for localising text on the loading screen, the editor window title and the editor loading screen.
• Changed the logo (currently using the logo from the Sergovsk map).
• Screenshots are now saved in JPG format.

### Main changes in version 0.6.3.2:

• Switched to the XAudio2 + X3DAudio sound API.

### Main changes in version 0.6.3.1:

• Support for custom traffic light, signal and stop models;
• Numerous minor changes and fixes.

### Main changes in version 0.6.3:

• Initial memory usage optimisation;
• Support for custom road and rail splines;
• Implemented the ability to localise almost the entire game;
• Numerous other changes to the game and editor.

### Main changes in version 0.6.2.9:

• Switched to the SlimDX API;
• First stage of game optimisation;
• Rails and tram overhead wires separated;
• Numerous minor changes.

### Main changes in version 0.6.2.8:

• Reworked the speed calculation algorithms for non-rail vehicles;
• Added the ability to implement an autonomous running system for trolleybuses;
• Minor editor changes.

### Main changes in version 0.6.2.7:

• Fixed a bug that could cause multi-car trams to become uncoupled at track switches;
• Trams can now detect one another;
• Trolleybus poles will now come off the wires when passing a trolleybus switch at high speed (over 25 km/h);
• Added an initial version of mouse steering for wheeled vehicles;
• Added basic localisation of in-game text;
• Trams are now loaded from model.xml;
• Minor editor changes.

### Main changes in version 0.6.2.6:

• Fixed the problem of stops being skipped;
• Full compatibility with maps from previous game versions;
• Removed unnecessary data from the model_tram.xml structure;
• Added a system for generating a list of stops for tram runs;
• Fixed the run stop list: only stops relevant to the current vehicle type are now displayed;
• Fixed a crash occurring when a run had no stops;
• Added an initial version of AI vehicle lighting.

### Main changes in version 0.6.2.5:

• Added support for multi-car trams;
• Object optimisation through the addition of the "Cull Distant Objects" function;
• Added Map Mode to the game.

### Main changes in version 0.6.2.1:

• Added support for single-car trams;
• Automatic control restored from version 0.6.1.

### Main changes in version 0.6.2:

• Animated steering;
• Generation of a stop list for each run;
• Stops where trolleybuses and buses can stop simultaneously;
• Further improvements to automatic control;
• Fixed an error when starting the game with "None" selected in the "Schedule" field in the startup window;
• Fixed an error when manually specifying run travel times in the editor;
• Fixed an error when changing route types in the editor;
• Fixed an error when specifying the vehicle type as "Random" in bus and trolleybus schedules;
• Fixed an error when taking screenshots in fullscreen mode.

### Main changes in version 0.6.1:

• Fixed a bug preventing access to the rolling stock list in the "Schedules" panel;
• Fixed a bug affecting the display of route destination signs;
• Added the ability to specify a texture for a schedule;
• Added a "Random" option to the "Rolling Stock" drop-down menu in the "Schedule" panel;
• Added the ability to take screenshots using F10.

### Main changes in version 0.6:

• Added the ability to place objects (buildings, poles, etc.) on the map;
• Separate model.xml files for each model;
• Ability to select the rolling stock model for a schedule;
• Each object now has its own directory;
• In the startup window, the route list now corresponds to the selected vehicle type;
• Improved automatic control for buses and trolleybuses.

### Main changes in version 0.5:

• Required Microsoft .NET Framework version changed to 2.0;
• Rail and route structures completely redesigned; timetables introduced;
• Roads, bridges and traffic lights introduced;
• Trolleybuses and buses introduced;
• Cities are now loaded entirely from files;
• Trolleybus and bus models are also loaded from files (although these files can only be edited manually);
• The editor can now edit almost all aspects of maps;
• A huge number of other changes.

### Main changes in version 0.4:

• Tram cars gained additional doors, windows and side destination signs;
• LM-68M tram cars introduced;
• Added stop poles, the LVS-89 tram, and (following user requests) the LP-83 trailer car coupled to the LM-68M;
• Controls became somewhat more realistic;
• Added the ability to switch to controlling any other tram;
• Rail structure significantly redesigned;
• Switches now change position more realistically, and their position is visible;
• Headlights and turn signals introduced;
• Improved performance;
• Introduced an editor that could only view maps.

### Main changes in version 0.3:

• Added new settings, support for multiple players and joystick controls;
• Some file formats were changed, and settings are now saved in INI files;
• Added a loading screen, and object loading was significantly accelerated;
• Improved camera attachment to trams;
• Changed the controls and speed adjustment system;
• Trams gained two windows, two doors, a destination sign and an articulation joint;
• A new route, "A", and a new loop for it were added to the town;
• Improved time measurement;
• Changed the layover time at terminus stops depending on the time of the last departure.

### Main changes in version 0.2:

• Added overhead wires and pantographs for trams;
• Significantly improved performance (especially when many trams are present);
• Changed the controls;
• Added two-car trains;
• Improved movement and camera rotation relative to the tram;
• New sound environment.

## 9) Model and Texture Authors

• Author of the ZiU-682 and ZiU-683 trolleybus models: Denis (denisdolgushev@narod.ru, www.mafiadenis.narod.ru)
• Authors of the LiAZ-6212 bus model: Denis, Lexan
• Author of the LiAZ-5256 bus model: ???
• Authors of the PAZ-32051 bus model: Wall-E, LekSTR
• Author of the PAZ-4234 bus model: Himmel
• Author of the LVS-86 and LM-68M tram models: 71-630; conversion by Oleg Khlyupin
• Author of the ZiU-682V0A model: Unknown.

These models have been modified slightly.

• All other models were created by the game's developer.

You are welcome to contribute your own models, textures and sounds to the game.

## 10) Game Developers

The game was originally created by Sasha Slastenin.

Homepage: sashaslastenin.narod.ru

Starting with version 0.6, the game was developed by Andrey Nikolin.

Starting with version 0.6.2.1, the game was developed by Sergey Permyakov.

Versions 0.6.3.3 and 0.6.3.3.1 were developed by Artemiy Danilin (Trollebas), based on the work from game build 151.

Official game website (no longer active): https://trancity.ucoz.ru

Artemiy Danilin's development group: https://vk.com/trancity_sergovsk

Active Trancity discussion: https://vk.me/join/jUGhz9zx_O2OK5StDgDJ6Bbn4CGZI97LFdc=

Active Trancity group: https://vk.com/club197412165
