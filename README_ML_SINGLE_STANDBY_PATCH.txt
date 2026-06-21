ML SINGLE-STANDBY PATCH
=======================

Base ZIP patched:
- chattenalınancalisanhaldeamamllyok.zip

Requested behavior:
- ML/adaptive parking should not send both elevators to the predicted high-demand floor.
- If there is no active passenger work, exactly one available elevator waits at the ML-predicted high-demand floor.
- The standby elevator remains there while idle.
- If a real passenger call is assigned to the standby elevator, ML parking is cancelled and normal dispatch takes priority.

Main code changes in MainViewModel.cs:
1) Added Elevator 2 ML parking flag:
   - _elevator2IsParking

2) Added single-standby ML logic:
   - ParkSingleIdleElevatorAtMlFloor()
   - IsElevatorAvailableForMlStandby()
   - ParkElevator1AtMlFloor()
   - ParkElevator2AtMlFloor()

3) Updated CalculateBestFloor():
   - Reads the high-demand floor for the current hour.
   - Calls the single-standby logic instead of directly sending Elevator 1 only.

4) Updated dispatch logic:
   - ML parking elevators are treated as interruptible/available for real calls.
   - If Elevator 1 or Elevator 2 is selected while ML parking, parking is cancelled.

5) Updated timer behavior:
   - The system re-checks every 2 seconds whether a standby elevator should be positioned at the ML floor.
   - Hour changes still update the high-demand floor.

6) Updated energy parking interaction:
   - The elevator already waiting at the ML high-demand floor is not sent back to the ground floor by energy-saving mode.
   - The other idle elevator may still use the normal ground-floor energy parking rule.

7) After requests complete:
   - The system re-runs ML standby logic so one idle elevator returns to the high-demand floor.

Important note:
- The code was modified statically. It was not compiled in this environment because the .NET SDK is not available here.
