# Web pages:
Fleet page
`?page=fleet`

Mission page:
`?page=mission&id=<missionID>`

All pilots page:
`?page=pilots`

Single pilot page:
`?page=pilot&id=<callsign>`

All flights page:
`?page=flights`

Single flight page:
`?page=flight&id=<flightID>`

# JSON Queries:
Get list of all airport if server date is newer:
`?type=json&query=airports&date=<lastUpdateDateInS>`

Return structure : 
`
Array of airports[
ident:string,
type: string,
Name: string,
Municipality: string,
...
]
` 

Get data about fleet & planes:
`?type=json&query=fleet`

Get freight available on an airport:
`?type=json&query=freight&airport=<ICAO>

Save a flight: post query
`?type=json&query=save&cs=<callsign>&plane=<immat>&sicao=<start ICAO>&sfuel=&<start fuel>&stime=<start time>&eicao=<end icao>&efuel=<end fuel>&etime=<end time>&cargo=<cargo>&mission=<mission>&note=<note>&comment=<comment>`



