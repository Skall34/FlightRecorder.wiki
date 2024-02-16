Welcome to the FlightRecorder wiki!

Usage scenario : 

1. The pilot starts his flight simulator
* -> he selects a plane and fills the payload and fuel, and a start airport in the flight simulator. Once the plane loaded in located in the airport, the pilot will now check the flight recorder.

2. He starts the ACARS Flight recorder which automatically connects to the simulator.
* -> The ACARS fetchs the list of plane immatriculations and locations from a Google spreasheet.

3. The  pilot select a plane from the list in the Flight recorder.
* -> The acars verifies that the location in the simulator matches the plane location in the Google Sheet.
* -> The acars verifies that there is enough freight to be taken in the start airport.
* -> If the pre-flight checks are OK, the flight recorder indicates that the flight can be done (Green indicator).
* -> If the checks are KO, the flight recorder indicates which criteria is not fullfilled.

4. If the flight is not valid, the pilot can change the location in the flight simulator, or the choosen plane in the ACARS.

5. The pilot can switch to the flight simulator, and proceed the flight. The flight recorder automatically detects the engine start and stop.

6. When the flight is done (after shutdown of all the engine), the pilot can switch back to the ACARS
* -> The flight recorder computes a "flight note" by looking a some criterias:
> --Crashed ! 
> --Overspeed warning
> --Stall warning
> --Speed when descending landing gears
> --Speed when putting flaps
> --...

7. The pilot can save his flight which is then sent to the Google spreadsheet.







