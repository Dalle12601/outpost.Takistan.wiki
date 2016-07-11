Example call:

***
`_nah = ["Resupply", "Resupply OP Springfield", "marker_opspringfield_1",  "ASSIGNED", "marker_cargopickup_1", ["marker_E1", "marker_E2"]] execVM "task_deliver_to_FOB.sqf";`
***

This function takes 7 parameters:
* 0: Title of the task to make
* 1: Description for the task
* 2: Marker name where the suplies need to be delivered
* 3: Task state. Just use "ASSIGNED".
* 4: Where to spawn the cargo
* 5: Array of enemy spawnpoints

