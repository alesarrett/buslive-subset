# Test: a subset of bus lines

An experiment in building a map that shows only a few bus lines instead of the whole network.
In this case: E031-6, E031, E080, E105, E026 and U10 (off by default), between Vicenza, Padua, Piazzola, Rubano, Abano and Cervarese (Italy).

The map shows routes, stops and live bus positions, refreshed every 10 seconds.
Each bus also shows how many minutes it is running late or early, refreshed every minute, and a fan pointing in its direction of travel.
It is a single HTML page, with no server.
A web app manifest and icons let you add it to a phone's home screen as an app.

## Where the data comes from

- **Busitalia Veneto** operates the service and is the source of the data on lines and buses.
- **[BusOne](https://busone.app)** makes it available in open formats:
  - routes and stops as GTFS, embedded in the page when it was built;
  - bus positions and delays as GTFS Realtime, read directly by the browser.

Line E080 is run jointly with SVT (Società Vicentina Trasporti, the Vicenza public transport company), and SVT trips are not in the GTFS feed. Their scheduled times, taken from the SVT timetable booklet, are listed at the stops; times at intermediate stops are estimates. No live data is shown for them.

Base map: [OpenFreeMap](https://openfreemap.org), with data © OpenStreetMap contributors.

## Terms of use

For personal, non-commercial use only. This is an unofficial project, not affiliated with Busitalia Veneto or BusOne.
BusOne may suspend access to the data at any time.
