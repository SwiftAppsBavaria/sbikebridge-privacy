# Privacy Policy for sBikeBridge

Last updated: 2026-12-09

## Summary

sBikeBridge works on your Mac. There are no accounts, no cloud connection, no analytics and no
advertising. Your tours, routes and settings stay on your Mac. The app goes online for three
things only: the map display with Apple Maps, loading elevation data and – only if you turn it
on – Apple's place search for route names. With your own offline maps and without elevation
data from the internet, nothing leaves your Mac. All of this is described below.

## What data the app processes

- **Tours from your bike computer.** When your Garmin or Bryton device appears as a drive via
  USB and you have granted access once in the Open dialog, the app reads the recordings (route,
  times, altitude, heart rate, cadence, power) and copies them into your tour library.
- **Files you import** (FIT, GPX, TCX and others) and **photos** you attach to a tour. The app
  accesses no file without your selection; macOS enforces this through the App Sandbox.
- **GPS data for photos.** When you assign positions from a tour to photos, the app writes
  position, altitude and GPS time into copies of the photos – into the originals only if you
  choose so.
- **What you enter under "My Profile" and "My Bikes"** (e.g. weight, year of birth, bikes). It is
  used only for analysis on your Mac, such as estimated power.

## What the app stores on your Mac

- **The tour library** in the folder you chose for it: the tours, their notes, tags and
  attachments, your bikes, comparisons and the detected known routes. While the library is open,
  it also contains a small lock file with your computer's name, so that two computers do not
  write to the same library at the same time.
- **Settings, backups of device settings and caches** in the app's protected container. The
  caches (simplified routes for comparison and search) can be rebuilt at any time.
- **Elevation data**, if you load it, in the folder you chose for it.
- **macOS's permission to reopen your library, maps and devices at the next launch.** Folder
  paths are stored, not contents.

All of this is removed when you delete the app, its container and your library.

## Internet connections

**Map display with Apple Maps.** With Apple Maps as the map source, the app loads map tiles for
the area you are viewing. Apple receives the request for that area – not your tour as a whole
and no information about which routes you ride. If you choose your own **offline maps** in the
settings, no maps are loaded from the internet.

**Elevation data.** For elevation correction and for photos placed next to the track, the app
can use an elevation model. It loads missing parts from the freely available "Terrain Tiles" on
Amazon Web Services. Only the name of a tile is transmitted – a 1° × 1° square, roughly
100 × 100 km – not the places of your tours or photos. Data is loaded only if you have chosen a
folder for the elevation model, and then
- when assigning GPS data to photos and in a tour's elevation correction, each time after asking
  you,
- in Settings › Map at the push of a button,
- without asking only if you have turned on elevation correction on import and, with it, "Load
  missing tiles for this automatically".

After that, the elevation model works without the internet.

**Name suggestions for routes.** In Settings › General you choose where the names for your known
routes come from: manually only, from the offline maps (both without the internet), or from the
offline maps and, outside them, Apple's place search. Only with the third choice does the app
send **individual points** of a route without a name to Apple – the turnaround point and, if
needed, start, finish and the highest point – and receive place names in return. Tracks, times
and other data are not transmitted; every suggestion is applied only after you confirm it. If
offline maps are selected as the map source, the app never asks Apple.

Apple's privacy policy applies to Apple Maps and place search; according to Apple, such requests
are not associated with your Apple ID. The privacy notice of Amazon Web Services applies to the
elevation data. As with any internet connection, the service sees your connection's IP address.

## Permissions

- **Files and folders you select** – library, imports, photos, maps, elevation data and your bike
  computer as a drive. The app has no access to other files.
- **Network access (outgoing)** – only for the connections described above. The app contacts no
  other addresses and reports nothing.

## No sharing, no analytics

There is no advertising, no analytics, no crash reports to third parties and no accounts. The
app shares your tours with no one; only when you export yourself is a file created that you
control.

## Contact

Andreas Heiligtag · support@swiftappsbavaria.com
