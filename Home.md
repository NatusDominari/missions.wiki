# Eden mission making tips

Here are some general **Eden** mission making tips.

### How to make a unit intelligently patrol the area

* Place an opfor group on the map.
* Open the leader attributes.
* Type: ``[group this, getPos this, 50] call BIS_fnc_taskPatrol;`` in the init field. What that does it says - ok, take your group and patrol the area making 50m waypoints spread. 

### How to make a unit intelligently defending the area

* Place an opfor group on the map where you want your group to defend.
* Open the leader attributes.
* Type: ``[group this, getPos this] call BIS_fnc_taskDefend;`` in the init field.

### How to make a unit intelligently attack the objective

* Place an opfor group on the map where you want your group to attack from.
* Place an invisible marker on where the objective is. Name it (for example _ObjectiveMarker_).
* Open the leader attributes.
* Type: ``[group this, getMarkerPos "ObjectiveMarker"] call BIS_fnc_taskAttack;`` in the init field.

### How to make entire platoon (or bigger) defending several key objectives

* Place opfor groups on initial positions.
* For each guarding opfor unit create a single GUARD waypoint. Waypoint's position should be near the group's initial position.
* In order of importance, place GUARD triggers without area. Open the trigger attributes and set correctly the _Trigger Type_ to _Guarded By (Side)_. See more [here](https://community.bistudio.com/wiki?title=2D_Editor:_Triggers&redirect=no#Type).

What this does is - the first placed guard trigger is considered as most important objective and will be defended by opfor at all costs. The 2nd placed guard trigger is less important and so on. **Every unit with guard waypoint will participate in defending those objectives**. This is very useful for creating a dynamic mission without the need for extensive scripting. To find out more go [here](https://community.bistudio.com/wiki/Waypoint:Guard).