# San Marcos Road Explorer

Interactive map of the NCHRP Research Report 855 Expanded Functional Classification of public streets in
San Marcos, Texas (2025 pilot). Filter roads by matrix cell (roadway type × context), confidence, review flag,
existing TxDOT class or road name; click a road for its classification and the reasons behind it.

- `index.html` – the explorer (no build step, no external map tiles)
- `segments.json` – 2,984 segments, EPSG:2278 feet relative to the city-limit origin, simplified to 3 ft for display
- `boundary.json` – city limit
- `crashes.json` – 11,925 geocoded TxDOT CRIS crashes 2017–2025 in and within 250 ft of the city limit, with year,
  KABCO severity, collision type and the linked road segment only (no dates, times, narratives, person or vehicle data)

Data: TxDOT 2025 Roadway Inventory; City of San Marcos GIS; classification by this study. Study codes such as
S3 are for convenience and are not official NCHRP codes. Agreement with existing classifications is not accuracy.
Regenerate the data with `05_Code/12_explorer_data.py` in the project.
