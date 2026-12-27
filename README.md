# Beleg- & Dokumentenscanner (Gemini API)

Eine moderne Single-File-Web-App (`beleg-scanner.html`), die Bilder und PDF-Dokumente (z. B. Kassenbons, Rechnungen, Verträge oder Behördenbriefe) über die **Gemini API** ausliest, strukturiert als JSON verarbeitet, in einer Übersichtstabelle darstellt und als **Excel-optimierte CSV-Datei** exportiert.

> **Hinweis:** Das Projekt ist bewusst als kompakte HTML-Datei ohne Build-Step gehalten – intern jedoch stark abstrahiert (DI-Container, Event-Bus, Middleware-Store, Retry-Logik, Glassmorphism-UI).

## Features

- **Upload & Vorschau:** Drag-and-Drop für Bilder und PDF-Dateien inkl. Bildvorschau und PDF-Indikator.
- **Strukturierte KI-Extraktion:** Nutzt `responseMimeType: "application/json"` mit striktem `responseSchema`.
  - Datum
  - Absender / Händler
  - Gesamtbetrag
  - Kategorie (z. B. Lebensmittel, Technik, Vertrag, Sonstiges)
  - 1-Satz-Zusammenfassung
  - Fristen (z. B. Kündigungsfrist oder Zahlungsziel)
- **Lokale Verwaltung:** Ergebnisse bleiben in `localStorage` erhalten; einzelne Einträge oder die gesamte Tabelle können gelöscht werden.
- **Excel-CSV-Export:** Semikolon-getrennt (`;`) mit UTF-8-BOM (`\uFEFF`), damit Umlaute und Spalten in Excel direkt korrekt angezeigt werden.
- **Programmatische Steuerung:** Enthält `window.BelegScannerAPI` sowie eine `window.postMessage`-Schnittstelle für automatisierte Workflows.
- **Design:** Mehrschichtiges Dark-Glassmorphism-UI mit animierten Ambient-Orbs, Blueprint-Raster, Custom-Tokens und Mikro-Animationen (responsive für Desktop, Tablet und Smartphone).

## Nutzung

1. `beleg-scanner.html` herunterladen und direkt in einem modernen Browser öffnen (kein lokaler Server oder Build-Prozess nötig).
2. Einen gültigen **Gemini API-Key** im entsprechenden Feld eingeben (wird ausschließlich lokal in `localStorage` gespeichert).
3. Optional das gewünschte Modell wählen (Standard: `gemini-2.5-flash`).
4. Bild oder PDF per Drag-and-Drop oder Dateiauswahl hochladen und Analyse starten.
5. Einträge in der Tabelle prüfen und über den Export-Button als CSV für Excel herunterladen.

## Programmatische Steuerung (`window.BelegScannerAPI`)

Die App kann zusätzlich über die Browser-Konsole oder per `window.postMessage` gesteuert werden (z. B. API-Key/Modell setzen, Einträge verwalten, CSV-Export auslösen).

## Sicherheit & Datenschutz

- **API-Key:** Wird clientseitig im `localStorage` des Browsers abgelegt. Datei nicht mit gespeichertem Key auf öffentlichen Rechnern oder in öffentlichen Repos teilen.
- **Datenübertragung:** Hochgeladene Dokumente werden zur Analyse direkt aus dem Browser an die konfigurierte Gemini API gesendet.

## Abhängigkeiten

- **Tailwind CSS** (per CDN eingebunden – Internetverbindung erforderlich)
- **Google Gemini REST API** (eigener API-Key erforderlich)