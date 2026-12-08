# Stundenzettel wiki!

Diese Anwendung ist eine browserbasierte Web-App für Leistungsnachweise und Stundenzettel,
zugeschnitten auf die Schreinerei Edwin Felten (inklusive konfigurierbarem Briefkopf/Logo, Stammdaten, Cloud-Sync und Exportfunktionen. 

## Funktionsübersicht

* Auftragsdaten & Stammdaten (Kunde, Projekt, Datum, Einsatzort)
* Autocomplete über datalist und ein eigenes Autocomplete-Popover für mehrzeilige Textfelder (Tätigkeit und Material)
* automatische Ergänzung von Adresse/Projekt/Stundensatz sowie Verwaltung von Kunden, Projekten, Firmendaten, Belegnummernkreis und JSON-Export/-Import.  
​* Leistungspositionen & Kalkulation 
* Karten- und Tabellenansicht
* Start-/Endezeit, Pausenzeit (inkl. Schnell-Buttons)
* optionaler 15-Minuten-Rundung
* Qualifikationsstufen (Meister, Geselle, Auszubildender, Pauschale)
* Spracheingabe (Web Speech API) 
* optionaler Preis-/ MwSt.-Berechnung inklusive Anfahrt und Materialkosten
​* Digitale Unterschriften & Fotodokumentation
 Zwei Signaturfelder (Auftragnehmer & Auftraggeber) mit editierbarem Ort/Datum und Bearbeiten-Sperre  
* Foto-Upload/Kamera mit automatischer Komprimierung, optionalem Zeitstempel/GPS, Tags (Vorher, Nachher, Mangel, Analyse, Material), Bildunterschriften und Lightbox-Ansicht.
* Export, Teilen & Drucken: Ausgabe-Center mit Beleg-Check, 
* Word-Export (.docx via docx.js)
* Excel-Export (.xlsx via ExcelJS), CSV-Export, DIN-A4-Druckansicht 
* Teilen-Funktion (Web Share API, WhatsApp, E-Mail, Zwischenablage).  
​* Lokaler Speicher & Firebase-Sync: 
Lokale Speicherung im localStorage (mit Speicherplatzanzeige) plus Anbindung an Firebase Cloud Firestore mit Offline-Cache und anonymer Anmeldung. 
 
​
## Ausgabe

### Zentrales Ausgabe-, Export- & Versand-Center

​* Beleg-Checkliste vor der Ausgabe: 
Zeigt auf einen Blick den Status für Kunde & Ort, Unterschriften (AN / AG), Preise sowie die Foto-Anlage inklusive Gesamtstunden.

​* Direkte Export-Optionen: 
Auswahl der Zeitdarstellung (Start, Ende & Dauer, Nur Dauer, Ohne Zeiten) und direkter Umschalter zum Ein-/Ausblenden der Preiskalkulation im selben Dialog.
​Gebündelte Aktionen: Word (.docx), Excel (.xlsx), DIN-A4 Druck/PDF, CSV sowie Teilen-Menü, WhatsApp, E-Mail, Text-Vorschau und Foto-Download als .jpg.

### Gespeicherte Nachweise

Alle gespeicherten Leistungsnachweise werden synchronisiert und archiviert

* ​Schnellfilter-Chips mit: Alle, Offen (ohne Unterschrift), Unterschrieben, Mit Fotos und Aktueller Monat

​* Filter-Summenzeile & Status-Badges: Zeigt Anzahl und summierte Stunden der gefilterten Nachweise sowie grüne (Kunde ✓) bzw. gelbe (Offen) Badges und ein Direkt-Ausgabe-Icon (Senden) auf jeder Karte.
