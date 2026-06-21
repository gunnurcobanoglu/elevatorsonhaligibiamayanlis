CALL-FLOOR PRIORITY PATCH
=========================

Base ZIP patched:
- chatten_ml_single_standby_fixed.zip

Problem observed:
- One elevator was waiting at the ML high-demand floor (e.g., floor 6), but a call from that same floor was assigned to the other elevator far away (e.g., floor 14).

Reason:
- The same-floor assignment dictionary could keep an old/stale floor assignment.
- The dispatcher checked that old assignment before recognizing that an idle/ML-standby elevator was already waiting at the call floor.

Fix:
1) If an elevator is already idle/standby at the requested floor, it gets the highest priority for that call.
2) If both elevators are already at the requested floor, the one with lower active load is selected.
3) Stored same-floor assignments are now kept only if the assigned elevator is still really serving/going to that floor.
4) Stale same-floor assignments are removed automatically before scoring.

Expected behavior:
- If Elevator 1 waits at floor 6 due to ML standby and a call comes from floor 6, Elevator 1 takes the passenger.
- The far elevator is not selected unless the elevator at the call floor is unavailable or full.
