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
- **Wetter:** Zuhause und je ein Arbeitsort, mit Luftfeuchte. Zuhause steht das Wetter zur
  Abfahrt jeder Person, am Arbeitsort zu Hin- und Rückweg dieser Person (Arbeitszeiten pro
  Person in den Einstellungen). Dazu ein Hinweis bei möglicher Glätte und der **Tagesverlauf**
  der nächsten 24 Stunden. Über die Knöpfe Temp., Regen, Wind und Feuchte wählt man das
  Diagramm (Regen mit Wahrscheinlichkeit und Menge in mm, Wind mit Böen und Richtung);
  die Wahl bleibt gespeichert.
- **Automatisches Blättern** pausiert, sobald man auf einer Seite scrollt oder tippt, und
  läuft nach 10 Sekunden ohne Bedienung weiter.
- **Notizen:**
  - **To-Do:** Aufgaben eintippen oder per **Mikrofon** einsprechen, abhaken, löschen.
  - **Einkauf:** Einkaufsliste, eintippen oder einsprechen. Mehrere Sachen auf einmal mit Komma
    oder „und“ („Milch, Brot und Eier“). Doppeltes wird nicht doppelt eingetragen, Gekauftes
    abhaken und mit „Gekaufte löschen“ aufräumen. Wird wie To-Do beim Blättern übersprungen.
  - **Pinnwand:** Erinnerungen als Zettel, optional mit Datum. Fällige Zettel („Heute“,
    „Überfällig“) sind dick umrandet.
    Zettel können auch eine **Uhrzeit** bekommen. Mit einem ntfy-Thema (Einstellungen →
    Erinnerungen per Push) kommt dann eine **Push-Nachricht** in der ntfy-App, zur Uhrzeit oder,
    ohne Uhrzeit, um 8 Uhr. ntfy plant höchstens 3 Tage im Voraus; spätere Zettel plant die App
    ein, sobald sie in diesem Zeitraum auf einem der Handys offen ist. Eine eingeplante Nachricht
    kommt auch, wenn der Zettel vorher gelöscht wird.
  - Ohne Einrichtung bleiben Notizen **nur auf diesem Gerät**. Zum Teilen siehe unten.

Preise und Wetter aktualisieren sich alle 10 Minuten, oder über den Pfeil oben.

## Notizen und Einstellungen zwischen Handys teilen (optional)
To-Do, Einkaufsliste und Pinnwand werden dann in einer Datei `notizen.json` in einem **privaten**
GitHub-Repository gespeichert. Abgeglichen wird nach jeder Änderung und jede Minute.
Gleichzeitige Änderungen auf zwei Handys werden zusammengeführt, Gelöschtes bleibt gelöscht.

Einmalig einrichten:
1. Auf GitHub ein neues **privates** Repository anlegen, z. B. `notizen` (leer lassen).
2. GitHub → Profilbild → **Settings** → **Developer settings** → **Personal access tokens** →
   **Fine-grained tokens** → **Generate new token**:
   - Name: z. B. „Tankpreise-Handy“, Ablaufdatum nach Wunsch,
   - **Repository access:** *Only select repositories* → nur `notizen`,
   - **Permissions → Repository permissions → Contents:** *Read and write*,
   - erstellen und den Token (`github_pat_…`) kopieren.
3. In der App: Einstellungen → **Notizen und Einstellungen teilen** → Repository (`benutzername/notizen`) und
   Token eintragen → **Jetzt abgleichen**. Auf jedem Handy, das mitmachen soll.

Neben den Notizen werden auch die Einstellungen abgeglichen (Spritsorte, Wohnort, Personen mit
Arbeitsort und Arbeitszeiten, Anzahl, Korridor, Umkreis, Touren, Tankerkönig-Schlüssel). Es gilt
die zuletzt gemachte Änderung. Nur auf dem jeweiligen Gerät bleiben: automatisches Blättern,
Bildschirm anlassen, gewählte Tour, Diagramm-Ansicht sowie Repository und Token. Abschaltbar
mit „Auch Einstellungen abgleichen“.

Der Token liegt danach auf dem Handy und gilt nur für dieses eine Repository.
Läuft er ab, steht in den Notizen „Abgleich fehlgeschlagen“, dann einen neuen eintragen.

## Als Bildschirm an der Wand
In den Einstellungen: **Seiten automatisch wechseln**. Es geht durch alle Seiten eines Bereichs,
dann zum nächsten Bereich. „Tour“ und „To-Do“ werden übersprungen. Dazu kommen **Bildschirm anlassen** und
**Vollbild**. Das Handy dauerhaft ans Ladegerät hängen. Bei alten Akkus regelmäßig prüfen,
ob er sich aufbläht.

## Datenquellen
Preise: Tankerkönig (MTS-K, CC BY 4.0). Strecken: OSRM / OpenStreetMap.
Ortssuche: Nominatim / OpenStreetMap. Wetter: Open-Meteo. Nur Deutschland, kein Autogas.
