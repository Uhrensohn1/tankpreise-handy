# Tankpreise fürs Handy

Dunkle Anzeige der günstigsten Tankstellen: am Wohnort, an zwei Arbeitswegen und auf
geplanten Touren. Läuft im Handy-Browser, auch auf einem alten Handy als Dauerbildschirm.

**Adresse:** https://uhrensohn1.github.io/tankpreise-handy/

## Aufs Handy holen
1. Die Adresse in **Chrome** öffnen.
2. Menü (⋮) → **Zum Startbildschirm hinzufügen**. Danach startet sie wie eine App.
3. Beim ersten Start öffnen sich die Einstellungen: Wohnort und Arbeitsorte suchen und den
   passenden Treffer antippen, Spritsorte wählen, den **Tankerkönig-Schlüssel** eintragen
   (derselbe wie beim Tankpreis-Alarm). Ohne Schlüssel laufen Demo-Daten.

Alle Einstellungen bleiben **nur auf dem Handy** gespeichert. In diesem Repository stehen
keine Orte und keine Schlüssel.

## Bedienung
Oben die **Bereiche**, darunter deren **Seiten** (antippen oder wischen):

- **Tanken:** Zuhause, Person 1, Person 2, Tour
  - **Tour:** beliebiges Ziel eingeben. Die festen Arbeitswege bleiben unverändert, die
    letzten Ziele werden gemerkt.
  - **Navi:** öffnet Google Maps mit der Tankstelle als Ziel.
- **Wetter:** Zuhause und je ein Arbeitsort. Mit Wetter zur Hin- und Rückfahrt (Uhrzeiten in
  den Einstellungen), Hinweis bei möglicher Glätte und **Tagesverlauf** der nächsten
  24 Stunden (Temperatur als Linie, Regen als Balken).
- **Notizen:**
  - **To-Do:** Aufgaben eintippen oder per **Mikrofon** einsprechen, abhaken, löschen.
  - **Pinnwand:** Erinnerungen als Zettel, optional mit Datum. Fällige Zettel („Heute“,
    „Überfällig“) sind dick umrandet.
  - Notizen bleiben **nur auf diesem Gerät** gespeichert.

Preise und Wetter aktualisieren sich alle 10 Minuten, oder über den Pfeil oben.

## Als Bildschirm an der Wand
In den Einstellungen: **Seiten automatisch wechseln**. Es geht durch alle Seiten eines Bereichs,
dann zum nächsten Bereich. „Tour“ und „To-Do“ werden übersprungen. Dazu kommen **Bildschirm anlassen** und
**Vollbild**. Das Handy dauerhaft ans Ladegerät hängen. Bei alten Akkus regelmäßig prüfen,
ob er sich aufbläht.

## Datenquellen
Preise: Tankerkönig (MTS-K, CC BY 4.0). Strecken: OSRM / OpenStreetMap.
Ortssuche: Nominatim / OpenStreetMap. Wetter: Open-Meteo. Nur Deutschland, kein Autogas.
