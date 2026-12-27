# Scriptora 0.1
Upload all files at repository root, enable GitHub Pages from main / root. Open HTTPS URL in Safari, Share > Add to Home Screen. First online visit required for offline cache. LocalStorage is device/browser-specific; export JSON backups regularly. PDF uses browser print dialog, not a dedicated typesetting engine. EPUB 3 is generated locally as ZIP; external EPUBCheck and iOS device testing pending. No native Swift app, cloud sync, advanced print layout, DOCX, image editor or collaboration yet. Typewriter mode is a font/paper treatment and synthesized key sounds, not a mechanical animation. Story tools are text fields. No external dependencies.

## Version 0.2
IndexedDB mit transaktionaler Speicherung, Migration aus LocalStorage (Original bleibt erhalten), Speicherstatus, bis zu 30 lokale Bibliotheksstände (bei Änderungen etwa alle fünf Minuten und vor Löschungen/Importen), Einzelbuch-Export .scriptora und Bibliotheksbackup JSON. Import ersetzt die Bibliothek nach Bestätigung; vorher wird ein lokaler Stand gesichert. Externe Backups über Dateien/iCloud Drive manuell speichern. Kein automatischer Cloud-Abgleich. Browserdaten können auch IndexedDB löschen. Nur eine App-Instanz gleichzeitig bearbeiten. Bilder werden weiterhin nicht unterstützt. Vor Updates extern sichern. Browser- und iPhone-Laufzeittests stehen aus.

## Version 0.3 – Typewriter Studio
Open the writing tab and select Typewriter Studio. Adjust brightness, temperature, night mode and synthesized sound in the settings. The existing rich-text editor is moved into the studio without changing its storage or export handlers. Preferences are stored separately in localStorage. The light is a simulated effect, not hardware display brightness. Browser and iPhone runtime testing remains necessary.

## 0.4
Precision Typewriter: beweglicher beleuchteter Schreibkopf, Stempelanimation, untere Schreibzeile und einstellbarer Zeilenabstand (1,2–3,0). Einstellungen lokal gespeichert. Manuskript und Exportlayout unverändert. Browser-/iPhone-Praxistests ausstehend.

## 0.5
Dark manifest defaults, dynamic browser theme color and optional fullscreen in supported browsers. Installed window chrome may require reinstalling the PWA; iOS fullscreen support varies.

## Version 0.6
Papieransicht mit simulierter Walzenperspektive, fünf Papierarten, drei proportionalen Formaten, vier Layouts und eigenständigen Notizprojekten. Die Papieransicht ist eine kontinuierliche visuelle Simulation, keine physische Seitensatz-Engine. Bestehende IndexedDB bleibt erhalten.

## Version 0.7
Mechanik, Absatz-Ausrichtung, Zoom, Schriftgröße, Seitenränder und gemeinsame Lichtsimulation. Browser- und EPUB-Tests noch ausstehend.
