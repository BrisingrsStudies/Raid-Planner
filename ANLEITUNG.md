# Raidplaner „Die Planlosen Helden“ – Einrichtung & Technik

Die Seite liegt auf **GitHub Pages**, der gemeinsame Stand in einer **Firebase Realtime Database**.
Damit sieht jeder mit dem Link sofort, was ein anderer abhakt oder einträgt. Ein Konto braucht dafür niemand.

Dateien im Repo:

| Datei | Wofür |
|---|---|
| `raidplaner/index.html` | die Seite selbst (vorher `raidplaner.html`, beim Hochladen in `index.html` umbenennen) |
| `raidplaner/database.rules.json` | die Sicherheitsregeln zum Reinkopieren in Firebase |
| `raidplaner/README.md` | kurzer Guide für die Gilde |
| `raidplaner/ANLEITUNG.md` | diese Anleitung (Einrichtung + Code-Erklärung) |

---

## Teil A – Firebase einrichten (ca. 10 Minuten)

1. Öffne **https://console.firebase.google.com** und melde dich mit deinem Google-Konto an.
2. Klick auf **Projekt erstellen** und gib als Name z. B. `planlose-helden` ein. **Google Analytics** schaltest du aus, das brauchst du nicht. Dann klickst du auf **Projekt erstellen**.
3. Links im Menü: **Erstellen → Realtime Database → Datenbank erstellen**.
   - Standort: **Belgien (europe-west1)**
   - Sicherheitsregeln: **Im gesperrten Modus starten**
4. In der Datenbank oben auf den Tab **Regeln** gehen. Dort alles löschen, den Inhalt von `database.rules.json` einfügen und auf **Veröffentlichen** klicken.
5. Links oben auf das Zahnrad → **Projekteinstellungen**. Unter „Meine Apps“ auf das Symbol **`</>`** (Web) klicken.
   - Spitzname: `raidplaner`
   - Das Häkchen bei „Firebase Hosting“ setzt du **nicht**.
   - Dann auf **App registrieren** klicken.
6. Jetzt zeigt Firebase einen Block `const firebaseConfig = { … }` an. Die Werte darin kopierst du.
   - **Wichtig:** Prüf, ob dort auch `databaseURL` steht. Falls nicht, findest du die Adresse oben auf der Realtime-Database-Seite. Sie sieht ungefähr so aus: `https://planlose-helden-default-rtdb.europe-west1.firebasedatabase.app`.

## Teil B – Zugangsdaten in die Seite eintragen

1. Öffne `raidplaner.html` in einem Editor (VS Code, Notepad++ …).
2. Ganz oben im `<script>`-Teil steht der Block `FIREBASE_CONFIG`. Dort trägst du die Werte aus Schritt A6 ein:

```js
const FIREBASE_CONFIG = {
  apiKey: "AIza…",
  authDomain: "planlose-helden.firebaseapp.com",
  databaseURL: "https://planlose-helden-default-rtdb.europe-west1.firebasedatabase.app",
  projectId: "planlose-helden",
  storageBucket: "planlose-helden.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc…"
};
```

3. Speichern und die Datei in **`index.html`** umbenennen.

Der `apiKey` ist kein Passwort. Er darf öffentlich auf GitHub liegen, die Daten werden über die Regeln aus Teil A4 geschützt. Wenn GitHub dazu eine Warnung schickt, kannst du sie ignorieren.

## Teil C – Auf GitHub Pages veröffentlichen

1. Auf GitHub → **New repository** → Name `raidplaner` → **Public** → **Create repository**.
2. Dort auf **uploading an existing file** klicken, dann `index.html` (und gern auch `README.md` und `database.rules.json`) reinziehen und auf **Commit changes** klicken.
3. Im Repo: **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main**, Ordner **/ (root)** → **Save**
4. Nach 1–2 Minuten ist die Seite erreichbar unter
   `https://<dein-github-name>.github.io/raidplaner/`
5. Diesen Link postest du in Discord und pinnst ihn am besten an.

**Test:** Öffne die Seite auf dem PC und auf dem Handy. Oben sollte ein grüner Punkt mit „Live verbunden“ stehen. Wenn du am PC einen Boss abhakst, ist er auf dem Handy sofort auch abgehakt.

## Später etwas ändern

- **Aufstellung, Häkchen, Notizen:** Das macht jeder direkt auf der Seite. Es wird sofort für alle gespeichert.
- **Taktiken, neue Bosse, neue Raids:** Dafür bearbeitest du `index.html` auf GitHub (Stift-Symbol → Commit). Nach ca. 1 Minute ist die Seite aktualisiert. Der Link bleibt gleich, und die gespeicherten Daten bleiben erhalten.
- **Backup:** Firebase → Realtime Database → **⋮ → JSON exportieren**.

## Was die Statusanzeige bedeutet

| Punkt | Text | Bedeutung |
|---|---|---|
| grün | Live verbunden | alles gut |
| gelb | Verbindung unterbrochen | kurz offline, wird automatisch nachgeholt |
| rot | Nur lokal | `FIREBASE_CONFIG` ist noch nicht ausgefüllt |
| rot | Firebase nicht erreichbar | Config falsch oder Netz weg |
| rot | Datenbank verweigert den Zugriff | Regeln aus A4 fehlen oder sind falsch |

## Grenzen

- **Jeder mit dem Link kann ändern.** Das ist Absicht, damit niemand ein Konto braucht. Es heißt aber auch: Wer Unsinn reinschreibt, kann das tun. Poste den Link deshalb nur im Gilden-Kanal und mach ab und zu ein Backup.
- Die Regeln lassen nur das erwartete Format zu: Häkchen ja/nein, Namen höchstens 40 Zeichen, Notizen höchstens 60. Größere Datenmengen kann darüber also niemand reinschreiben.
- Der kostenlose Firebase-Tarif (Spark) reicht für eine Gilde locker.

---

## Code-Erklärung: der neue `<script>`-Teil

Datei: **`raidplaner/index.html`**, alles zwischen `<script type="module">` und `</script>` am Ende.
HTML und CSS oben sind gleich geblieben. Neu sind nur die Statuszeile `<p id="sync">` unter dem Untertitel und die `.sync`-Regeln am Ende des zweiten `<style>`-Blocks.

### `<script type="module">`
`type="module"` heißt: Das Skript darf `import()` benutzen (siehe Abschnitt 7). Variablen bleiben außerdem im Skript und landen nicht global auf `window`. Deshalb gibt es keine `onclick="…"` im HTML mehr, sondern Event-Listener (Abschnitt 6).

### Abschnitt 1 – `FIREBASE_CONFIG` und `SDK`
- `FIREBASE_CONFIG`: die Zugangsdaten deines Projekts. Steht dort `"HIER_EINTRAGEN"`, läuft die Seite im lokalen Testmodus.
- `SDK`: die Adresse, von der die offizielle Firebase-Bibliothek geladen wird (Version 10.12.2, fest angegeben, damit sich nichts unbemerkt ändert).

### Abschnitt 2 – feste Daten
`CC` (Klassenfarben), `R` (Raids mit Bossen, Taktiken und Startaufstellung), `BF` (Buffs je Klasse), `BL()` (zeichnet die Buff-Karten), `fmt()` (macht Überschriften in den Taktiken fett) und `h()` (macht Text HTML-sicher) sind **unverändert** aus deiner alten Datei übernommen.
- `const B=R.shift();R.unshift(...)`: nimmt Barrow Deeps vorne aus der Liste und setzt es als zwei Raids wieder ein, einen pro Gruppe. So entstehen die Tabs „Gruppe 1“ und „Gruppe 2“.

### Abschnitt 3 – `r.def`
```js
R.forEach(r=>{r.def=r.groups[0][1].map(p=>[...p]);while(r.def.length<r.size)r.def.push(["","","",""])});
```
Für jeden Raid wird eine Kopie der Startaufstellung als `r.def` angelegt. Das ist die Vorgabe, die angezeigt wird, solange in der Datenbank für eine Zeile noch nichts steht. Mit `while` wird die Liste mit leeren Zeilen aufgefüllt, bis sie so lang ist wie der Raid groß (10/20/40).

### Abschnitt 4 – gemeinsamer Stand
- `const S={}`: hier liegt der aktuelle Stand aus der Datenbank, pro Raid:
  `S["barrow1"] = { bosses: {0:true}, members: {0:{n:"Kalornadas",c:"Krieger",r:"Tank",t:""}} }`
  (`n` = Name, `c` = Klasse, `r` = Rolle, `t` = Notiz).
- `let write=()=>{}`: Platzhalter-Funktion. Später wird sie entweder durch „in Firebase schreiben“ oder durch „in localStorage schreiben“ ersetzt. Der restliche Code ruft immer nur `write(pfad, wert)` auf und muss nicht wissen, welcher Modus gerade läuft.
- `lsGet` / `lsSet`: lesen und schreiben localStorage. Sie sind in `try/catch` verpackt, weil manche Browser (z. B. im privaten Modus) dabei einen Fehler werfen.
- `let cur=...`: welcher Tab offen ist. Wird aus `localStorage` gelesen, damit beim nächsten Besuch derselbe Tab offen ist. `findIndex` liefert `-1`, wenn nichts gespeichert ist, und `Math.max(0, …)` macht daraus Tab 0.
- `row(r,i)`: liefert Zeile `i` des Raids `r`. Steht in der Datenbank etwas (`x`), wird das genommen, sonst die Vorgabe aus `r.def`. `|| ""` sorgt dafür, dass fehlende Felder als leerer Text ankommen.
- `isDown(r,i)`: Ist Boss `i` besiegt? `!!` macht aus `true`/`undefined` ein sauberes `true`/`false`.
- `status(kind)`: setzt Text und CSS-Klasse der Statuszeile. Die Klasse (`live`, `off`, …) bestimmt die Farbe des Punkts.
- `schedule()` + `focusout`-Listener: Wenn jemand anderes etwas ändert, wird die Seite neu gezeichnet. Tippst du in dem Moment gerade selbst in ein Feld, würde das Neuzeichnen deinen Cursor rauswerfen. Deshalb gilt: Ist gerade ein Eingabefeld aktiv, wird nur `pending=true` gemerkt, und neu gezeichnet wird erst, wenn du das Feld verlässt (`focusout`).

### Abschnitt 5 – `render()`
Zeichnet Tabs, Bosse, Zusammenfassung, Tabelle und Buffs. Das ist im Wesentlichen dein alter Code mit drei Unterschieden:
1. `L=r.def.map((_,i)=>row(r,i))` holt jede Zeile über `row()`, also Datenbank vor Vorgabe.
2. Statt `onclick="…"` haben Buttons und Felder jetzt `data-…`-Attribute: `data-tab="2"`, `data-boss="0"`, `data-i="3" data-f="1"` (Zeile 3, Feld 1 = Klasse).
3. Die Eingabefelder haben `maxlength`, passend zu den Firebase-Regeln.

### Abschnitt 6 – Klicks und Eingaben
- **Tabs:** `closest("[data-tab]")` findet den angeklickten Button, auch wenn man genau auf den Text klickt. Dann wird der Tab gewechselt, gemerkt und neu gezeichnet.
- **Boss-Button:** `e.preventDefault()` verhindert, dass der Klick die `<details>`-Taktik auf- oder zuklappt. Dann wird `raids/<raid>/bosses/<nr>` auf das Gegenteil des aktuellen Werts gesetzt.
- **Tabelle (`change`):** Das Event feuert, wenn du ein Feld verlässt oder im Dropdown etwas auswählst. Die Zeile wird geholt, das geänderte Feld (`data-f`) ersetzt und die **ganze Zeile** als `{n,c,r,t}` nach `raids/<raid>/members/<nr>` geschrieben. Weil jede Zeile ein eigener Eintrag ist, überschreiben sich zwei Leute nicht gegenseitig, solange sie verschiedene Zeilen bearbeiten.

### Abschnitt 7 – Start
- `connectFirebase()`:
  - `await import(SDK+"…")` lädt die Firebase-Bibliothek erst jetzt. Fehlt die Config oder ist Firebase nicht erreichbar, stürzt die Seite deshalb nicht ab.
  - `getDatabase(initializeApp(FIREBASE_CONFIG))` verbindet mit deiner Datenbank.
  - `onValue(ref(db,"raids"), …)` meldet sich als „Zuhörer“ an. Firebase ruft diese Funktion sofort einmal mit dem aktuellen Stand auf und danach **jedes Mal, wenn irgendwer etwas ändert**. Das ist der Live-Teil. Der Stand wird in `S` übernommen, dann wird neu gezeichnet.
  - `.info/connected` ist ein Sonderpfad von Firebase, der `true` oder `false` meldet, je nachdem, ob gerade eine Verbindung besteht. Daraus kommt der grüne oder gelbe Punkt.
  - `write=(path,val)=>set(ref(db,path),val)` ersetzt den Platzhalter. Ab jetzt schreibt jede Änderung in Firebase. Firebase zeigt die Änderung bei dir sofort an und schickt sie im Hintergrund an alle anderen.
- `useLocal()`: der Testmodus ohne Firebase. Er liest den Stand aus localStorage, und `write` zerlegt den Pfad `raids/barrow1/bosses/0` in seine Teile, setzt den Wert in `S` und speichert. `??={}` legt `bosses` bzw. `members` an, falls es das noch nicht gibt.
- Die letzten Zeilen: Erst wird einmal gezeichnet (mit der Vorgabe). Ist eine Config eingetragen, wird Firebase verbunden. Klappt das nicht, geht es per `.catch` in den lokalen Modus mit roter Meldung. Ohne Config geht es direkt in den lokalen Modus.
