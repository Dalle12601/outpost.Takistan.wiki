Example call:

***
`_nah = ["Recover Vehicle", "Recover a damaged vehicle", "marker_scrap",  "ASSIGNED", "marker_recover_1", ["marker_rv_e_1", "marker_rv_e_2"]] execVM "task_get_disabled_vehicle.sqf";`
***



This function takes 7 parameters:
* 0: Title of the task to make
* 1: Description for the task
* 2: Marker name where the vehicle needs to be delivered
* 3: Task state. Just use "ASSIGNED".
* 4: Where to spawn the vehicle
* 5: Array of enemy spawnpoints
