Example call:
-------------------------------------------------------
`_nah = ["Rescue Patrol", "Rescue a patrol from an ambush", "marker_patrol_1",  "ASSIGNED", ["marker_rp_e_1", "marker_rp_e_2"]] execVM "task_help_our_guys.sqf";`
-------------------------------------------------------

This function takes 7 parameters:
* 0: Title of the task to make (string)
* 1: Description for the task (string)
* 2: Marker name to spawn our guys at (marker name)
* 3: Task state. Just use "ASSIGNED". (string)
* 4: Enemy spawn position 1 (marker name)
* 5: Enemy spawn position 2 (marker name)
