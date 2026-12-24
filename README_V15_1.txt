OPEN ROAD — QUEENS ROAD V15.1 ASSET LOADER REPAIR

CONTENTS
- Open_Road_Queens_Road_V15.html: repaired V15.1 game page
- assets/: the supplied CC0 GLB asset packs
- V14_5_GOLDEN_MASTER_UNMODIFIED.html: preserved original baseline

WHAT WAS FIXED
- Corrected the parked delivery vehicle filename to delivery-flat.glb.
- Reworked asset counters to track all 60 requested models.
- Failed loads now increment a visible failure count and record the failing URL/error in the browser console.
- A zero-success load now clearly reports that the page needs to be served over HTTP rather than opened as file://.

IMPORTANT ANDROID RUNNING INSTRUCTIONS
1. Extract this ZIP completely. Do not open the HTML from inside the ZIP.
2. Keep the assets folder beside Open_Road_Queens_Road_V15.html. Do not rename either.
3. A local static HTTP server app is required on Android. Set its document/root folder to the extracted Open_Road_V15 folder and start it.
4. Open the local URL shown by that app in Chrome, adding /Open_Road_Queens_Road_V15.html if the app shows only the base address.
5. The address should begin http://127.0.0.1: or http://localhost: — not file://.

VALIDATION
The source ZIP was structurally valid. All referenced model filename patterns were checked against the supplied asset archive. This package has not been runtime-tested inside Chrome on the user's phone; actual browser loading still depends on the local server and internet access for the Three.js CDN imports.
