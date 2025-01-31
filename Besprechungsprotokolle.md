# 21.01.

- für's Einlesen der Daten und zum Visualisieren: https://github.com/astrojarred/magic-ml-images/
- Kaiser kann kontaktiert werden für Remote Machine
- Was sind "true shower parameters"?
- git & workflow:
  - ein Branch pro Person
  - gitignore für data
  - conventional commits: https://gist.github.com/qoomon/5dfcdf8eec66a051ecd85625518cfd13#types 
  - entwickeln in Python-Dateien (src), später ins Notebook
  - Für jedes ML-Modell ein Python-Modul + ggf. ein "Common"-Modul
  - Verzeichnis für Klassifizierung und True-Shower jeweils
  - Ruff-Extension für VS-Code
  - Dokumentation so auf Vertrauensbasis 🤙

# 31.01.

- für hexagonale CNNs:
  - https://ieeexplore.ieee.org/abstract/document/9338369?casa_token=Gm7cSrbidbAAAAAA:qt-nZEMyNHlUXCGhx9Ky-O5iaT_QYWylkQiPa3g5Ek0EPE-kkGeZdSqLHrngJwXuvsZ4gU0PBBKUGA
  - https://ieeexplore.ieee.org/abstract/document/8853238
- Klärung der Parameter in eigenem Dokument
- Baseline-Algorithmus zur Klassifizierung:
  - Bilder aneinanderhängen
  - Durchschnitt bilden später als Option
  - Kombination mit Hillas, mit Stereo, mit beidem
- Achtung: Stereo kann NaN sein, dann hat der Cleaning-Algorithmus Probleme!
- Arbeitsaufteilung:
  - Flo -> Datenaufbereitung
  - Mario -> Baseline Klassifizierer
  - Bjarne -> Baseline True Shower