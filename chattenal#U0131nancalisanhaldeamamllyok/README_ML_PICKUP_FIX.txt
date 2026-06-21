Smart Elevator ML + Passenger Pickup Fix Notes
=============================================

This patched version includes the following changes:

1) ML / data-driven demand analysis
- Added an EventType column to CSV/Excel records.
- EventType values are inferred as CallCreated, PickedUp, Completed, Emergency, or Parking.
- RebuildParkingModel now counts only CallCreated records when detecting high-demand floors.
- This prevents PickedUp, Completed, Emergency, and Parking records from distorting hourly demand analysis.
- ComputeMetrics was updated to separate CallCreated, PickedUp, and Completed records.
- Peak-hour logic was aligned with 07:00-09:00 and 17:00-19:00 intervals.
- Energy constants were updated to 0.005 kWh/floor loaded and 0.003 kWh/floor empty.

2) Passenger pickup mechanism
- Current-floor pickup/drop-off operations are handled before direction calculation.
- DetermineDirection and DetermineDirection2 now return 0 safely when there is no stop above or below the current floor.
- This prevents Min()/Max() errors when the only stop is the current floor.
- PickedUp data logging now stores the current passenger count after boarding instead of passengerCount - 1.

3) Notes
- This code was statically patched. It was not compiled in this environment because dotnet SDK is not installed here.
- Recommended first test cases:
  a) Elevator starts at the same floor as the call.
  b) Elevator has only one stop on the current floor.
  c) Multiple passengers board at the same floor.
  d) Generate CSV data and run RebuildParkingModel.
