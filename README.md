Module 4 — Airport Baggage-Tracking Edge Nodes (Case Study 11)
Student: Juveriya Tasneem · USN 1NC23CI024
Live demo: https://module-4-airport-baggage-edge-nodes-6mpr88.freebuff.site/
A single self-contained HTML file: open `index.html` in any browser (or double-click it).
No build step, no dependencies, no internet required.
What the demo shows
Nine-step crypto pipeline per bag: seal, verify, IBE, CP-ABE, SSE, FE, PRE, HE, guard
"Run bag lifecycle" button that walks a bag through every stage with a live log
Tamper attempt -> record rejected (HTTP 400) and the threat index rises
Spoof burst -> node quarantined (HTTP 423); Reset node clears it
Airline access via proxy re-encryption with a 30-minute grant countdown
Rotating bag tag and 500 m grid-cell location, sealed record display
Privacy metrics: differential-privacy noisy count (Laplace, sensitivity 1.0,
epsilon 0.75), plus Item-CF / interactive-feature-encryption style dwell queries
Scraping guard: more than 10 scans in 5 s triggers quarantine
Note: the cryptographic outputs shown are deterministic simulated placeholders for
demonstration, not real keys or ciphertexts.
Open it
Live: https://module-4-airport-baggage-edge-nodes-6mpr88.freebuff.site/
Locally: double-click `index.html`
