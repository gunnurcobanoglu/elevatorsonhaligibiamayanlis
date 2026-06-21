Patch built on top of: elevator_pink_ml_pickup_fixed.zip
=========================================================

This patch adds three related fixes:

1) Same-floor batching with call-count awareness
- Added _floorAssignedElevator dictionary.
- When a floor is first assigned to an elevator, later calls from the same floor keep the same elevator if capacity is available.
- The log now prints how many calls exist at that floor.
- This prevents passengers from the same floor from being split between two elevators unnecessarily.

2) Drop-off + immediate same-floor call handling
- HandleStopOperations and HandleStopOperations2 refresh pickupRequests after drop-off.
- If a new call arrives from the same floor while the elevator is still serving that floor, it is included before the door-closing stage.
- This prevents the elevator from dropping off a passenger and then closing immediately while a new passenger at the same floor was just called.

3) Cleanup
- When all calls from a floor are picked up, the floor assignment is cleared.
- Emergency reset also clears the floor assignment dictionary.

Recommended tests:
- Two passengers call from floor 7 and one passenger calls from floor 4.
- Elevator drops a passenger at floor 12, then a new call is sent immediately from floor 12.
- More than one call is sent from the same floor before the elevator arrives.

4) Current-floor multi-call fix
- Removed the single-passenger HandleSameFloorPickup path from HandleElevatorCall.
- Even if the elevator is already on the call floor, the request is now processed through ProcessRequests / ProcessRequests2.
- This makes current-floor calls use the same multi-passenger pickup logic as normal stops.
- It prevents two calls from the same current floor from being counted incorrectly or handled one-by-one with premature door closing.
