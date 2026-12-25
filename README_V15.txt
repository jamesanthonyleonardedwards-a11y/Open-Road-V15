OPEN ROAD — QUEENS ROAD V15 ASSET INTEGRATION

WHAT'S INCLUDED
- Open_Road_Queens_Road_V15.html: separate V15 development build.
- V14_5_GOLDEN_MASTER_UNMODIFIED.html: byte-for-byte copy of the V14.5 master.
- CC0 GLB model files: curated models are stored beside the V15 HTML file in the project root. The source archives and their documentation/previews are retained separately.

INTEGRATION
- The circular circuit has been replaced by a connected 4-by-4 street grid with junctions, lane markings, zebra crossings, curbs, sidewalks, and a central plaza.
- City blocks use 42 low-rise residential/commercial buildings, two landmark towers, parked cars, street trees, signs and road details.
- A neighborhood park, 16 traffic cars, 32 pedestrians, collision bounds, ramps and free driving share the same street map.
- A local Three.js bundle, textured GLB assets, cinematic start screen, enhanced WebAudio engine/road noise and the existing touch/keyboard controls are included. The included colormap atlas is a generated palette approximation because the source atlas was unavailable.
- GLB loading is asynchronous; repeated models share a cached source, and the HUD reports loaded instances and failures (120 placed assets).
- Selected GLB files are loaded from the project root beside the V15 HTML file.
- The V14.5 source copy is preserved unchanged. The V15 file is a separate additive build.

HOW TO RUN
Browsers block local-file fetches for GLB models. Serve the project folder over HTTP:
  npm install
  npm start
Then open:
  http://localhost:8000/Open_Road_Queens_Road_V15.html
On Android, use a local HTTP server app and select the extracted Open_Road_V15 folder as its web root.

TEST STATUS
- JavaScript module syntax check: passed (Node --check).
- Browser/WebGL runtime and target-phone performance test: verify on the target device. Three.js is served locally from node_modules; serve the folder over HTTP for the GLB files.

NOTES
V15 is a development build, not a claim of fully device-tested release. Check asset scale/placement, performance and handling on the target phone before treating it as final.
