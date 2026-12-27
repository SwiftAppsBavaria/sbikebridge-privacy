# sBikeBridge — Support

sBikeBridge is a macOS app for cyclists. It reads your rides from bike computers and from files – FIT, GPX, TCX and more, plus Garmin BaseCamp and Garmin Training Center –, keeps them in its own tour library and analyzes them: map, elevation profile and chart, statistics across all years, comparisons and recurring routes. If you like, photos of a tour get the GPS data of the recording.

## Help in the app

sBikeBridge includes complete help. Open it from the Help menu or with ⌘/ (Command-slash).

It explains setting up the library, importing, finding and viewing tours, GPS data for photos, statistics, comparisons, routes, bikes and profile, maps, settings, connecting devices and the keyboard shortcuts.

## Frequently asked questions

**My bike computer does not show up in sBikeBridge.**
Garmin and Bryton devices that appear on your Mac as a USB drive need to be granted access once: connect the device, choose File › Open Device… (⇧⌘E) and confirm the device’s drive in the dialog. After that, sBikeBridge recognizes it every time you plug it in. Devices that do not appear on your Mac as a drive cannot be read directly. Export their rides as FIT files (for example from the manufacturer’s web portal) and import them with Import Tours… (⇧⌘I).

**Which files can I import?**
FIT (Garmin, Bryton and many other devices and services), GPX, TCX, HAC (.tur), Ciclosport Data Manager (.cdm) and GoldenCheetah (.json), plus libraries from Garmin BaseCamp and Garmin Training Center. You can also drag single files or whole folders, subfolders included, onto the window or the app icon in the Dock.

**A tour was skipped during import.**
If the same tour is already in the library, sBikeBridge leaves it out. If the same ride exists in another format – say as GPX and as FIT – sBikeBridge asks before importing which version counts. The top of the import window shows how many files were skipped and why.

**sBikeBridge says “Tour Library Unavailable”.**
The library is on a drive that is not connected right now, or it was moved. Connect the drive and choose Try Again – or open another one with Open Other Library…. Hold down ⌥ while the app starts to choose a library.

**The elevation gain looks too high or too low.**
Barometric altimeters drift with the weather. In the tour, under Data Points, enter the correct elevation under Elevation Correction at places whose height you know; climb, chart and statistics then use it. The original file stays unchanged.

**Photos don’t get a location.**
First, the camera’s clock has to be matched: drag one photo to the spot on the map where it was taken, or choose Clock Was Right. Photos taken before the start, after the end or during a recording pause get no location; the photo list says why. JPEG, HEIC and TIFF are supported.

**How do I get an offline map?**
In Settings › Map, add an MBTiles file and choose it as the map source; the change takes effect after a restart. Where to get a map and how to create one yourself is described on the [Offline Maps](KARTEN_EN.html) page.

**How do I change the app’s language?**
macOS lets you choose a language per app: System Settings → General → Language & Region → Applications. Add sBikeBridge there and pick the language you want.

## Contact

SwiftAppsBavaria — support@swiftappsbavaria.com

If something goes wrong with an import or a device, please name the device model and, if possible, attach the file in question. That makes finding the cause much easier.
