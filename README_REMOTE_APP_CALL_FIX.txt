REMOTE APP CALL FIX
===================

Base ZIP patched:
- chatten_ml_single_standby_callfloor_priority_fixed.zip

Problem addressed:
- When a call came from the external application/mobile control side, the simulator could lose which elevator was assigned.
- The app could send a destination command before the elevator panel opened, so the target floor could be ignored or sent to the wrong elevator.

Changes:
1) MainViewModel now stores:
   - LastAssignedElevator
   - LastAssignedPickupFloor

2) Remote destination support was added:
   - SelectDestinationFromRemote(int targetFloor)

3) If the destination arrives too early:
   - It is queued for the assigned elevator.
   - When the passenger is picked up, the queued target floor is automatically applied.

4) HTTP server updates:
   - /call/{floor} now returns assignedElevator.
   - /dest/{floor} can be used to send a target floor to the assigned elevator.

5) Named Pipe server updates:
   - CALL:x now returns OK:CALL:x:ELEVATOR:n
   - DEST:x was added for automatic destination routing.
   - STATUS? now includes LAST_ASSIGNED:n

Recommended app-side sequence:
- Send CALL:6 or GET /call/6
- Read the assigned elevator from the response
- Send DEST:12 or GET /dest/12

If DEST is sent before the passenger is fully picked up, the simulator keeps it in a queue and applies it after pickup.
