# ⚔️ Raidplaner – Die Planlosen Helden (Allianz)

Unser gemeinsamer Raidplaner für **WoW Forever**: Aufstellung, Boss-Fortschritt, Taktiken und Buffs an einem Ort.
Alles, was hier eingetragen wird, sehen alle anderen **sofort**, auch auf dem Handy. Ein Konto braucht man nicht.

👉 **Zum Planer:** https://brisingrsstudies.github.io/Raid-Planner/

---

## So benutzt du den Planer

**Raid auswählen**
Oben in der Leiste stehen die Tabs: *Barrow Deeps Gruppe 1 / Gruppe 2*, *Hyjal Summit* und *Onyxias Hort*.

**Dich eintragen**
1. Such dir in der Tabelle **Raidmitglieder** eine freie Zeile.
2. Trag deinen **Charakternamen** ein und wähl **Klasse** und **Rolle** (Tank / Heiler / DPS).
3. In die **Notiz** kannst du z. B. „Ersatz“, „kommt später“ oder deinen Twink schreiben.
4. Gespeichert wird, sobald du das Feld verlässt. Einen Speichern-Button gibt es nicht.

**Taktiken lesen**
Klick auf einen Boss, dann klappt seine Taktik auf. Bei Bossen ohne Text sind die Mechaniken noch nicht bekannt.

**Boss abhaken**
Mit dem Knopf **offen / besiegt** neben dem Boss. Der Balken oben zeigt den Fortschritt des Raids.

**Buffs im Raid**
Unten siehst du, welche Klassen dabei sind und was sie mitbringen. Ausgegraute Klassen fehlen im Raid.

### Der Punkt unter dem Titel

| Punkt | Bedeutung |
|---|---|
| 🟢 Live verbunden | alles gut, deine Änderungen sehen alle |
| 🟡 Verbindung unterbrochen | kurz offline, wird automatisch nachgeholt |
| 🔴 rote Meldung | gerade wird nichts gespeichert, bitte einem Raidleiter Bescheid sagen |

### Spielregeln

- **Nur deine eigene Zeile ändern.** Andere Spieler trägt nur der Raidleiter um.
- **Bosse hakt der Raidleiter ab**, nicht jeder für sich.
- Wenn du absagen musst: Zeile nicht einfach leeren, sondern in die Notiz **„abgesagt“** schreiben und kurz im Discord Bescheid geben.
- Den Link bitte nicht außerhalb der Gilde teilen, denn jeder mit dem Link kann ändern.

---

## Für Raidleiter

### Taktik ändern oder ergänzen
Dafür brauchst du Schreibrechte im Repo. Die bekommst du vom Gildenleiter.

1. Hier im Repo `index.html` öffnen und oben rechts auf das **Stift-Symbol** klicken.
2. Mit **Strg + F** nach dem Bossnamen suchen. Die Raids und Bosse stehen im Block ab `const R=[` (etwa Zeile 135).
3. Ein Boss sieht so aus: `["Bossname","Taktiktext"]`. Ein Boss ohne Taktik hat stattdessen `["Bossname",E]`. Um eine Taktik einzutragen, ersetzt du das `E` durch `"Taktiktext"` (mit Anführungszeichen).
4. Für den Text gilt:
   - Neue Zeile = `\n`, Leerzeile = `\n\n`
   - Abschnittsüberschriften in GROSSBUCHSTABEN mit Nummer, z. B. `1. PHASE 1 – BODEN`, werden gold angezeigt.
   - `ABLAUF KURZ` als Überschrift für die Zusammenfassung am Ende
   - `Tipp:`, `Wichtig:`, `Aufstellung:` am Zeilenanfang werden fett.
   - **Keine geraden Anführungszeichen `"` im Text**, sonst geht die Seite kaputt. Stattdessen „deutsche“ Anführungszeichen verwenden.
5. Unten auf **Commit changes** klicken. Nach ca. 1 Minute ist die Taktik online. Eingetragene Spieler und Häkchen bleiben dabei erhalten.

**Tipp:** Wenn die Seite nach einer Änderung leer bleibt, fehlt meist ein Komma oder ein Anführungszeichen. Dann machst du die Änderung rückgängig: auf **History** klicken, den vorherigen Stand öffnen und den Text von dort wieder einfügen.

### Etwas zurücksetzen
Wenn jemand Unsinn eingetragen hat:
- Eine Zeile korrigierst du direkt auf der Seite.
- Mit Firebase-Zugang geht es auch dort: Firebase-Konsole → **Realtime Database** → `raids` → Raid → Eintrag löschen. Eine gelöschte Zeile zeigt danach wieder die Standardaufstellung.

### Backup vor dem Raid
Firebase-Konsole → **Realtime Database** → **⋮** → **Export JSON**.

---

Technische Einrichtung und Code-Erklärung: siehe [ANLEITUNG.md](ANLEITUNG.md).
