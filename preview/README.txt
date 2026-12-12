the5vs preview rebuild - how to open

1. Serve this folder over http (fonts do not load from file:// in Chrome):
     python3 -m http.server 8000
   then open http://localhost:8000/preview/
2. Arabic: the page has a language toggle in the header, or add ?lang=ar to the URL.
3. Nothing here is deployed. Files changed: preview/index.html, preview/assets/.
   What changed and what was left out: preview/CHANGES.md
