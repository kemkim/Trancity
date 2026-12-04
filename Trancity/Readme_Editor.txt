# Read Me! Trancity Editor (Transedit) Manual

## 0) Installation and Launch

Installation is performed by extracting the contents of the archive to any convenient location.

**Please note:** Running the game directly from the archive may result in unpredictable errors!

Minimum system requirements:
• Windows XP or later;
• .NET Framework: 2.0 (Windows XP only) or 3.5 SP1 (newer Windows versions);
• Latest DirectX 9.0c (June 2010);
• SlimDX Runtime for .NET 2.0 (available here: https://code.google.com/archive/p/slimdx/downloads);

## 1) General Information

When you start the editor, you will be presented with a 3D viewing mode. To switch to the top-down view (referred to as "Map Mode"), press Ctrl+Tab.

The editor allows you to edit maps. You can build splines in the form of roads or rails, place traffic lights and signals on splines, create routes along splines, and set up vehicle depots.

You can also build both trolleybus and tram overhead wire networks. Various objects can be placed on the map. The main coordinates are specified in metres, making it easier to edit .city files using a text editor.

The editor is controlled using keyboard keys and key combinations.

## 2) Basic Controls

• A/Z - In Map Mode, rotates the map. This feature does not currently work correctly with stops, traffic lights, signals or objects. The rendering of rotated splines is also currently incorrect. The map's rotation angle is not saved when the map is saved and is not remembered when the editor is launched again.

• Q - Resets the map to its original position after rotation.

• Ctrl - When creating curved splines, keeps the spline along the radius of the turn. When creating overhead wires, helps align them.

• Ctrl+S - Save the map.

• Ctrl+Tab - Switches to 3D viewing mode. Camera rotation controls are currently unreliable.

• Ctrl+W - Switches to Map Mode. This mode is not intended for 3D viewing.

• Ctrl+NumPlus and Ctrl+NumMinus - Zoom in and out in Map Mode.

• Ctrl+U - Undo the last action. Does not work with changes made in the GUI (routes, schedules).

• Shift - When creating overhead wires and splines, places them along a special 1-metre grid.

## 3) Creating Splines (Roads and Rails)

To create a spline, select the "Rails and Roads" section. Then choose either roads or rails. When selecting a road, the corresponding icon will be displayed. You can now start creating splines.

To create a straight section, select a straight rail or road spline. You can use the 1-metre grid by holding Shift. Click on the ground with the left mouse button. A blue selection that extends as you move the mouse will appear. This is your spline. Its length is displayed next to "l:". Once you have selected the desired length, click the left mouse button again. The spline will be created.

To connect another spline, move it towards an existing spline and repeat the same procedure.

Creating a curved spline works in almost the same way. You can rotate the second part of the spline using the A/Z keys.

Raise or lower splines using D/C. Adjust the width of roads using S/X.

To make smooth turns, you can hold Ctrl. This allows you to create turns with a specific radius without outward bulges. It can also be used to make road widening or narrowing sections straight.

**DO NOT FORGET TO CONNECT YOUR SPLINES!** If they are not connected, routes will not be able to follow them.

At stop locations, you should split the splines so that vehicles do not stop, for example, right at the beginning of an intersection.

If you want to select a spline without deleting it, enable the "Selection Mode" checkbox. Splines are deleted by clicking them with the left mouse button.

## 4) Creating Overhead Wire Networks

To create an overhead wire network, select the "Overhead Wires" section.

To create trolleybus wires, select the icon labelled "Trolleybus Overhead Wires". For tram wires, select the number 1.

Overhead wires are created in almost the same way as straight splines. The differences are that you need to hold Ctrl to keep the wires level, use A/Z to rotate them, and D/C to raise or lower them.

A section of overhead wire can be deleted using the left mouse button. If you encounter a bugged trolleybus wire section, you can also try deleting it by clicking the mouse wheel (middle mouse button).

Build trolleybus overhead wire junctions carefully, moving them slightly to the side of the main wire. The junction should not be excessively large; it should simply allow the trolleybus to pass through.

Try to build tram overhead wires either as a slight zigzag or as a straight line. Avoid excessive deviations at turns.

(P.S. Tram overhead wires can also be used as cables for RusTroll.)

## 5) Creating Vehicle Depots

To create vehicle depots, select the "Depots" section. A newly created world initially contains one depot named "Depot".

You can change its name.

To create parking areas for vehicles inside a depot, you need to select special splines. First, place the depot entrance by clicking the appropriate spline with the left mouse button. The entrance spline will be highlighted in green. Then place the exit, which will be highlighted in red.

After that, you can select "Parking Tracks" and highlight the sections where vehicles will be parked.

Depot runs should start and end at the depot exit and entrance, respectively.

## 6) Creating Stops

To create public transport stops, select the "Stops" section.

Place each stop on a separate spline (that is, not directly next to an intersection and not on an excessively long section of road).

If the stop is placed on rails, you do not need to change the checkboxes. If it is placed on a road, uncheck "Tram". The "Bus" and "Trolleybus" checkboxes will be selected automatically.

Next, change the stop's name. If you cannot think of a name, simply number the stops to avoid confusion later.

You do not need to specify routes directly at the stop. If there are many routes, you can change the stop model.

Moving stops works correctly.

Adding new splines to an existing stop does not work properly. A new spline will not work unless the stop itself is moved, and routes will not recognise the new spline.

## 7) Creating Traffic Lights and 8) Signals

These features are not covered in this manual for the time being.

• S/X - In traffic light placement mode, changes the position of the traffic light relative to the road.

## 9) Creating Routes

To create a route, select the "Routes" section and click the "Add Run" button.

Next, find the route's terminus and start creating the route from there by selecting splines with the left mouse button.

To avoid selecting every spline individually, you can press Z. This automatically follows the route to the first intersection or junction and moves the camera there.

Once you have created almost the entire route, finish it on the spline where you originally started.

A depot run differs in that its starting point is the depot exit. If the "To Depot" checkbox is enabled, the vehicle will display the "TO DEPOT" destination sign while travelling, and its final destination will be the depot entrance.

The game supports both automatic travel time calculation and manual calculation, where you drive the route yourself.

However, always make sure that tram and trolleybus routes have overhead wires along their entire length (relevant to version 0.6.3.1).

## 10) Creating Schedules

A schedule is a timetable for a particular route.

To open the schedule menu, select any route and enable the "Show Schedules" checkbox.

If no schedule exists, create one.

You must specify the assigned depot and make sure it is suitable for the type of vehicle the schedule is intended for. For example, assigning a tram depot to a trolleybus or bus route would be pointless and incorrect.

Next, add runs.

Departure times can be set to any valid time between 00:00 and 23:59.

You can select any existing route variant for a run.

The arrival time will be calculated automatically by the game, or based on the travel time you specify manually in the "Travel Time" field for the run.

You can also restrict the vehicles available to AI drivers on the route by selecting any vehicle type available in your game.

## 11) Creating Objects

You can load almost any model as an object, including buildings, overhead wire infrastructure and many other things.

To open the object menu, select the "Objects" section.

In the current version of this build, three Building models with different colours are available.

Select an object, click the "Add Object" button and choose its location in the world.

Each object will be assigned a number (Obj x).

You can rotate an object using the A/Z keys or Ctrl+Left Arrow and Ctrl+Right Arrow.

Raise or lower an object using D/C. Ctrl+D/C moves the object vertically in increments of 0.1 metres.

## 12)

---

## 8) Version History

### Main changes in version 0.6.3.3.1:

• Editor: Added the ability to undo changes using a keyboard shortcut.
• Editor: Overhead wires are now displayed in orange while being edited.
• Editor: Added a button that opens the new editor manual.
• Editor: Added the ability to take screenshots using F10, with unique filenames.
• Editor: Added some preliminary features for future development: buttons for building overhead wires together with roads and rails, and a "Route with Autonomous Running" checkbox.
• Editor: Implemented 3D viewing mode, although camera rotation is still unreliable.
• Editor: Added the ability to calculate trolleybus routes with autonomous running.
• Editor: Cursor coordinates are now displayed in metres (kilometres are still used in editing modes).
• Editor: Wires, objects and roads can now be raised or lowered in increments of 0.1 metres.
• Editor: Bugged wires can now be removed using the mouse wheel button.

### Main changes in version 0.6.3.3 (some changes made by Artemiy Danilin, Trollebas):

• Editor: Added a new "Undo" button to the top toolbar.
• Roads are now displayed correctly.
• Error messages translated into Russian.
• Roads are bright again to maintain compatibility with older roads from version 0.6.3.1.
• Added support for localising text on the loading screen, the editor window title and the editor loading screen.
• Changed the logo (currently using the logo from the Sergovsk map).
• Screenshots are now saved in JPG format.

### Main changes in version 0.6.3.2:

• Reworked the algorithms for creating and rendering splines (lighting fixed and unnecessary polygons removed).

### Main changes in version 0.6.3.1:

• Support for custom traffic light, signal and stop models;
• Editor: Improved localisation;
• Editor: Added the ability to change the signal system's signal offset;
• Editor: Added the ability to change the height of traffic lights and signals;
• Editor: Added the ability to change the distance between the control box and the tram switch;
• Editor: Added the ability to select objects on the map using the mouse;

### Main changes in version 0.6.3:

• Initial memory usage optimisation;
• Support for custom road and rail splines;
• Implemented the ability to localise almost the entire game;
• Fixed incorrect overhead wire power disconnection in the editor;
• Fixed a crash when calculating a tram run in the editor;
• Fixed a bug that prevented the object panel functionality from working in the editor;
• Fixed the editor functions "Check Connections" and "Find Minimum Curve Radius";
• Fixed system sound playback in the editor;
• Fixed the updating of the list of stops for a run in the editor.

### Main changes in version 0.6.2.9:

• Switched to the SlimDX API;
• First stage of game optimisation;
• Rails and tram overhead wires separated;
• Editor: Fixed a negative stop index error caused by incorrect saving of a run's stop list;
• Editor: Fixed the "Update All Run Stops" button;
• Fixed a rare crash caused by the error "Function does not support floating-point values";

### Main changes in version 0.6.2.8:

• Reworked the speed calculation algorithms for non-rail vehicles;
• Added the ability to implement an autonomous running system for trolleybuses;
• Minor editor changes.

### Main changes in version 0.6.2.7:

• Minor editor changes.

### Main changes in version 0.6.2.6:

• Fixed the problem of stops being skipped;
• Full compatibility with maps from previous game versions;
• Added a system for generating a list of stops for tram runs;

### Main changes in version 0.6.2.5:

• Added support for multi-car trams;
• Object optimisation through the addition of the "Cull Distant Objects" function;
• Added Map Mode to the game.

### Main changes in version 0.6.2.1:

• Added support for single-car trams;
• Automatic control restored from version 0.6.1.

### Main changes in version 0.6.2:

• Generation of a stop list for each run;
• Stops where trolleybuses and buses can stop simultaneously;
• Fixed an error when manually specifying run travel times in the editor;
• Fixed an error when changing route types in the editor;
• Fixed an error when specifying the vehicle type as "Random" in bus and trolleybus schedules;

### Main changes in version 0.6.1:

• Added the ability to specify a texture for a schedule;
• Added a "Random" option to the "Rolling Stock" drop-down menu in the "Schedule" panel;

### Main changes in version 0.6:

• Added the ability to place objects (buildings, poles, etc.) on the map;
• Separate model.xml files for each model;
• Ability to select the vehicle model for a schedule;
• Each object now has its own directory;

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

• LM-68M tram cars introduced;
• Added stop poles, the LVS-89 tram, and (following user requests) the LP-83 trailer car coupled to the LM-68M;
• Rail structure significantly redesigned;
• Switches now change position more realistically, and their position is visible;
• Improved performance;
• Introduced an editor that could only view maps.

## 8) Model and Texture Authors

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

## 9) Game Developers

The game was originally created by Sasha Slastenin.

Homepage: sashaslastenin.narod.ru

Starting with version 0.6, the game was developed by Andrey Nikolin.

Starting with version 0.6.2.1, the game was developed by Sergey Permyakov.

Versions 0.6.3.3 and 0.6.3.3.1 were developed by Artemiy Danilin (Trollebas), based on the work from game build 151.

Official game website (no longer active): https://trancity.ucoz.ru

Artemiy Danilin's development group: https://vk.com/trancity_sergovsk

Active Trancity discussion: https://vk.me/join/jUGhz9zx_O2OK5StDgDJ6Bbn4CGZI97LFdc=

Active Trancity group: https://vk.com/club197412165
