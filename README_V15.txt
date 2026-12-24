OPEN ROAD — QUEENS ROAD V15 ASSET INTEGRATION

WHAT'S INCLUDED
- Open_Road_Queens_Road_V15.html: separate V15 development build.
- V14_5_GOLDEN_MASTER_UNMODIFIED.html: byte-for-byte copy of the V14.5 master.
- assets/: the five supplied CC0 asset archives extracted into separate folders, with original licences/readmes/model lists and previews retained.

INTEGRATION
- Suburban City: 24 low-rise house models placed around the outer neighbourhood.
- Commercial City: 16 commercial building models placed beyond the main playable circuit.
- Car Kit: 12 static parked vehicle models used as additional street dressing.
- City Roads: 8 road-detail models (construction barriers and street lights).
- GLB loading is asynchronous; the HUD reports the number loaded and any unavailable models.
- Asset URL folder paths have been checked against the extracted archive structure; all 24 curated model filenames exist.
- The V14.5 source copy is preserved unchanged. The V15 file is a separate additive build.

HOW TO RUN
Browsers block local-file fetches for GLB models. Extract this ZIP and serve the folder over HTTP:
  python -m http.server 8000
Then open:
  http://localhost:8000/Open_Road_Queens_Road_V15.html
On Android, use a local HTTP server app and select the extracted Open_Road_V15 folder as its web root.

TEST STATUS
- JavaScript module syntax check: passed (Node --check).
- Curated asset path/file existence checks: passed (24/24 model filenames).
- V14.5 golden-master comparison: exact match to the supplied V14.5 master.
- Browser/WebGL runtime and target-phone performance test: not executed here. First launch requires network access for the Three.js module CDN, plus local HTTP serving for the GLB files.

NOTES
V15 is a development build, not a claim of fully device-tested release. Check asset scale/placement and performance on the target phone before treating it as final.
