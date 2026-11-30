# SkyRelay

*[English](README.md) · **Deutsch***

Zwei kleine Bots, die Inhalte automatisch nach **Bluesky** weiterleiten — entstanden für
ein Fanprojekt, das Vereinsnachrichten dort verfügbar machen wollte, wo sie sonst fehlen.
Sport ist dabei kein Muss: Der Ticker lässt sich ebenso für Veranstaltungen, Vereine
oder andere Kanäle einrichten, dann ohne Spielplan-Anbindung.

Das Ziel ist bewusst fest auf Bluesky gelegt. Die **Quelle** ist austauschbar: Aktuell
gibt es einen WhatsApp-Kanal- und einen Instagram-Anschluss.

> **Inoffiziell.** Dieses Projekt steht in keiner Verbindung zu Meta, Bluesky oder
> irgendeinem Verein. Es greift auf inoffizielle Schnittstellen zu — bitte lies den
> Abschnitt [Risiken & Rechtliches](#risiken--rechtliches), bevor du es einsetzt.

---

## Die zwei Programme

| Programm | Betriebsart | Quelle (aktuell) |
|---|---|---|
| **`skyrelay-matchday.py`** | Spieltagsgebunden: läuft nur an Spieltagen, lauscht auf Live-Ereignisse und postet sofort | WhatsApp-Kanal |
| **`skyrelay-feed.py`** | Dauerbetrieb: prüft regelmäßig auf neue Beiträge | Instagram-Profil |

Benannt sind sie nach der **Betriebsart**, nicht nach der Quelle — damit ein
Quellenwechsel später keine Umbenennung erzwingt.

### Welche Quelle passt zu welcher Betriebsart?

Die Quelle ist derzeit fest mit dem jeweiligen Programm verbunden. Ob eine
Kombination überhaupt sinnvoll ist, entscheidet eine einzige Frage: **Meldet die
Quelle neue Beiträge von sich aus (Push), oder muss man sie regelmäßig abfragen?**

| Quelle | Ticker (ereignisgetrieben, Zeitfenster) | Feed (Dauerbetrieb, Abfrage) |
|---|---|---|
| **WhatsApp-Kanal** | ✅ umgesetzt — Beiträge erscheinen binnen Sekunden | ⚙️ möglich: Ticker ohne Spielplan mit weitem Zeitfenster (siehe unten) |
| **Instagram** | ❌ nicht sinnvoll — Instagram kennt kein Push; für Ticker-Tempo müsste man im Minutentakt abfragen, was zuverlässig zur Kontosperre führt | ✅ umgesetzt |
| **weitere Quellen** | nur mit Push-Unterstützung | wenn regelmäßiges Abfragen erlaubt ist |

**WhatsApp im Dauerbetrieb** braucht keinen Umbau: In der Konfiguration den
Spielplan leer lassen (`[team] openligadb_filter =`), `day_end` auf `23:59`
setzen und den Cron-Eintrag täglich statt nur an Spieltagen starten. Einzige
Einschränkung: Über Mitternacht entsteht eine kurze Lücke, weil sich das
Programm beendet und nach dem Neustart nur Beiträge des laufenden Tages annimmt.

**Neue Quellen** sind willkommen, aber vor dem Programmieren lohnt die Prüfung:
Gibt es eine brauchbare Bibliothek? Erlaubt der Dienst automatisierten Zugriff?
Und vor allem — kann er Ereignisse melden, oder verträgt er zumindest häufiges
Abfragen ohne Sperre? Erst wenn das geklärt ist, lohnt sich die Trennung von
Quelle und Ablaufsteuerung. Sprich uns über ein Issue an.

### Was `skyrelay-matchday.py` besonders macht

* **Spieltagserkennung** über [OpenLigaDB](https://www.openligadb.de): An spielfreien
  Tagen beendet sich das Programm sofort und baut gar keine Verbindung auf.
  Nicht auf Fußball beschränkt — gut gepflegt sind dort Fußball (1.–3. Liga,
  DFB-Pokal, Frauen-Bundesliga) und Eishockey (DEL, DEL2). Für Sportarten ohne
  Daten (etwa Basketball oder der Handball-Ligabetrieb) lässt sich die Erkennung
  abschalten; der Ticker läuft dann an jedem Tag, an dem er gestartet wird.
* **Spiel-Hashtag** wird automatisch erzeugt (`#KSCDSC` heim/auswärts korrekt herum),
  inklusive DFB-Pokal-Runden, und an jeden Beitrag gehängt.
* **Mehrere Mannschaften eines Vereins** lassen sich abdecken, sofern sie bei
  OpenLigaDB dieselbe Team-Nummer tragen — dann genügt es, ihr Ligakürzel in
  `league_shortcuts` zu ergänzen. Spielen an einem Tag beide, kann eine
  Kanal-Nachricht keiner Partie zugeordnet werden: die Beiträge bekommen dann
  statt der Spiel-Hashtags den `overlap_hashtag`, während die Profil-Statuszeile
  beide Partien nennt.
* **Profil-Statuszeile:** Die erste Zeile der Bluesky-Biografie schaltet zwischen
  „Bot ist an – 1. Spieltag …" und „Bot ist aus – nächstes Spiel …" um.
* **Bearbeitungen** im Kanal werden erkannt: Der alte Bluesky-Beitrag wird gelöscht
  und durch die korrigierte Fassung ersetzt.
* Überträgt Text, Bilder, Videos und erzeugt Link-Vorschaukarten.
* **Sprachnachrichten und Sticker** aus dem WhatsApp-Kanal werden übernommen.
  Bluesky kennt beides nicht: Aus einer Sprachnachricht wird ein Video mit
  animierter Wellenform (der Ton bleibt erhalten), aus einem Sticker ein Bild.
* **Videos werden nachgereicht:** Scheitert der Upload zur Video-API von
  Bluesky, geht der Beitrag sofort mit dem Vorschaubild raus — beim Ticker
  zählt die Zeit. Das Video bleibt liegen und wird in späteren Läufen erneut
  versucht; klappt es, hängt der Bot es als Antwort an den Beitrag. So wird
  aus einer vorübergehenden Störung bei Bluesky kein dauerhaft bebilderter
  Beitrag. Einstellungen dazu: `video_retry_*` in `skyrelay.conf`.

## Projektstatus

Beide Programme laufen produktiv und sind vollständig über `skyrelay.conf`
konfigurierbar — Verein, Kanäle, Konten, Texte und Dateinamen stecken alle dort,
im Code steht nichts Vereinsspezifisches mehr.

---

## Voraussetzungen

* **Linux, 64 Bit** (`x86_64` oder `aarch64`). Ein Raspberry Pi 3B+ genügt, aber das
  System muss 64-Bit sein — für 32-Bit (`armv7l`) gibt es keine passenden Pakete.
* **Python 3.10** oder neuer, dazu `python3-venv` und `tzdata`.
* **`ffmpeg`** (`sudo apt install ffmpeg`) — nur für Sprachnachrichten aus dem
  WhatsApp-Kanal. Fehlt es, werden Sprachnachrichten übersprungen, alles andere
  läuft unverändert weiter.
* Ein **Bluesky-Konto** für den Bot samt App-Passwort
  (Einstellungen → Datenschutz und Sicherheit → App-Passwörter).
* Für `skyrelay-matchday.py`: eine **separate WhatsApp-Nummer**, deren Verlust
  verschmerzbar wäre (siehe Risiken). Das Konto muss den Kanal abonniert haben.
* Für `skyrelay-feed.py`: ein **Instagram-Zweitkonto** für den Abruf.

## Installation

Aus dem Nichts, in einer Zeile:

```bash
git clone https://github.com/Vijabei/SkyRelay.git && cd SkyRelay && ./install.sh
```

`install.sh` prüft System, Architektur und Python-Version, holt den neuesten
Stand, legt ein virtuelles Umfeld unter `venv/` an, installiert die
Abhängigkeiten — und startet danach die Einrichtung. Es ändert **nichts** am
System: Fehlende Systempakete werden nur gemeldet, nicht automatisch
nachinstalliert (kein `sudo`, keine Überraschungen auf fremden Rechnern).

### Die drei Skripte

| Skript | Wofür |
|---|---|
| `./install.sh` | einmalig: System prüfen, venv anlegen, Abhängigkeiten holen |
| `./config.sh` | einrichten und später ändern — startet den Assistenten |
| `./update.sh` | neuen Stand holen, Abhängigkeiten nachziehen, Konfiguration ergänzen |

`config.sh` kennt zwei Abkürzungen:

```bash
./config.sh --check          # Konfiguration prüfen, nichts ändern
./config.sh --add-missing    # fehlende Schlüssel mit Erklärung nachtragen
```

### Aktualisieren

```bash
./update.sh
```

Holt den neuen Stand (und bricht ab, statt lokale Änderungen zu überfahren),
zieht `requirements.txt` nach und fragt die Schlüssel ab, die seither
dazugekommen sind. **Laufende Dienste werden nicht angefasst** — der nächste
cron-Lauf nimmt den neuen Stand von selbst. Ein Ticker, der gerade an einem
Spieltag lauscht, läuft mit dem alten weiter, bis er sich abends beendet.

## Konfiguration

Am einfachsten mit dem Einrichtungsassistenten:

```bash
./config.sh
```

Er öffnet ein **Menü im Stil von `raspi-config`** — mit Pfeiltasten bedienbar, auch
über SSH. Aus dem Hauptmenü lassen sich die Bereiche einzeln ansteuern, statt sich
durch alle Fragen am Stück zu arbeiten:

```
  1  Spieltags-Ticker    WhatsApp-Kanal → Bluesky
  2  Instagram-Feed      Instagram → Bluesky
  3  Kürzel für Hashtags
  4  Beiträge und Profil
  5  Aufbau der Beiträge (Kopfzeile, Quelle, Hashtags)
  6  Zeitfenster
  7  Anmeldung bei Bluesky prüfen
  8  Konfiguration prüfen
  9  Konfiguration nachziehen
  s  Sprache / Language
  0  Speichern und beenden
```

Das ist auch der bequeme Weg für spätere Änderungen: Ein einzelnes Kürzel
korrigieren oder das Zeitfenster verschieben dauert damit Sekunden. Oben zeigt das
Menü an, welche Pflichtangaben noch fehlen.

Der Assistent öffnet ein eigenes Fenster im Terminal: links die Bereiche, rechts
ein Formular, und unter jedem Feld steht, was es bewirkt. Bedienbar mit Tastatur
oder Maus, auch über SSH. In langen Listen – Verein, Liga, Kürzeltabelle –
genügt Tippen, um zu filtern: drei Buchstaben statt zwanzig Pfeiltasten.

Er ist für mindestens 96×28 Zeichen gebaut und sagt es, wenn das Fenster kleiner
ist. `F1` zeigt die Tastenbelegung, `Strg+S` speichert, `Strg+Q` beendet.
Der Farbton steht in `[general] theme` und lässt sich im Assistenten wechseln.

**Sieht alles grau aus?** Dann meldet das Terminal nur 16 Farben. Wieviele es
sein dürfen, entscheiden `COLORTERM` und `TERM` – und über SSH wird `COLORTERM`
nicht mitgeschickt. `./config.sh` sagt es beim Start und nennt die Abhilfe:

```bash
echo 'export COLORTERM=truecolor' >> ~/.bashrc
```

Fehlt `textual` (es steht in `requirements.txt`), fällt der Assistent
automatisch auf eine zeilenweise Abfrage zurück; erzwingen lässt sie sich mit
`SKYRELAY_SETUP_TEXT=1`. Die zeilenweise Abfrage ist auch der Weg für ein
Terminal ohne Vollbild und für alles, was ohne Tastatur läuft.

### Sprache der Bedienoberfläche

```ini
[general]
language = de     # de oder en; leer = wie das System eingestellt ist
```

Betrifft **nur den Einrichtungsassistenten**. Protokoll und Konsolenausgabe der
Bots sind immer englisch — so ist dieselbe Meldung überall dieselbe, egal wer
sie liest oder wohin sie kopiert wird.

Im Assistenten steht die Sprachwahl unter Punkt `s`. Angeboten wird, wofür ein
Katalog gebaut wurde; die Kataloge entstehen bei `./install.sh` und `./update.sh`
von selbst. Fehlen sie, spricht die Oberfläche Deutsch — die Sprache, in der sie
geschrieben ist.

Eine weitere Sprache beisteuern: siehe [CONTRIBUTING.md](CONTRIBUTING.md).

### Was gilt eigentlich gerade?

Eine Konfiguration wird über die Jahre undurchsichtig: Fehlt ein Schlüssel, gilt
still die Vorgabe aus dem Programm — man sieht der Datei nicht an, was tatsächlich
wirkt. Deshalb gibt jeder Bot darüber Auskunft:

```bash
venv/bin/python skyrelay-feed.py --show-config
```

Das listet jeden Wert, den die Programme lesen, mit seiner Herkunft:

```
[post]
  prefix                        (Datei)      ⚽ [Inoffizieller Bot]
  source_label                  (Datei)      WhatsApp-Kanal des Vereins
[feed]
  source_label                  (Vorgabe)    Beitrag auf Instagram
```

**Auskommentieren schaltet nichts ab.** Eine Zeile mit `#` davor zählt als
fehlend, und dann greift die Vorgabe aus dem Programm — die Einstellung wirkt
also weiter, nur eben mit einem anderen Wert. Wer etwas *weglassen* will, lässt
den Wert leer:

```ini
# keine Quellenangabe im Beitrag:
source_label =
# keine Kopfzeile:
prefix =
```

Dasselbe gilt für `standing_hashtag`. In der Übersicht oben ist der Unterschied
an der Herkunft ablesbar: `(Datei)` heißt „so steht es bei dir", `(Vorgabe)`
heißt „das Programm hat entschieden".

### Wie SkyRelay die Zeichengrenze einhält

Bluesky begrenzt einen Beitrag doppelt — die Lexikon-Definition von
`app.bsky.feed.post` sagt es genau:

```json
{ "type": "string", "maxLength": 3000, "maxGraphemes": 300 }
```

Also **300 Graphemes und 3000 Bytes**. Ein Graphem ist, was ein Mensch als ein
Zeichen sieht: `👨‍👩‍👧‍👦` besteht aus sieben Codepoints und 25 Bytes und zählt
trotzdem als **eines**. Eine API zum Nachfragen gibt es nicht — der Zähler in
der Bluesky-App läuft im Browser, und der Server sagt erst am fertigen Beitrag
Nein.

SkyRelay zählt deshalb selbst, nach derselben Regel (UAX #29), und rechnet vor
dem Aufteilen aus, **was dieser eine Beitrag tatsächlich trägt**: die Bausteine,
die das Layout auf ihn legt, deren Leerzeilen und den `(2/3)`-Zähler. Weil die
Anzahl der Beiträge wiederum die Breite des Zählers bestimmt, wird das in
Runden ermittelt, bis es sich einpendelt.

Was das ausmacht, zeigt derselbe Text mit verschiedenen Quellenzeilen:

| Quellenzeile | Rahmen | Beiträge |
|---|---|---|
| `🔗 [Quelle]: {label}` mit Beschriftung | 66 Zeichen | 2 |
| `🔗 [Quelle]` | 50 Zeichen | **1** |

Getrennt wird in dieser Vorliebe: Absatz, Satz, Wort, notfalls hart — **nie**
mitten in einer URL (Bluesky kürzt Links nicht, ein halber ist wertlos) und nie
mitten in einem Graphem-Cluster.

Für die Zählung ist das Paket `regex` empfohlen, das UAX #29 vollständig kann.
Fehlt es, rechnet SkyRelay mit einer eingebauten Näherung weiter, die alles
abdeckt, was real vorkommt — Umlaute, Emoji mit Hautfarbe, ZWJ-Folgen, Flaggen.
**Ein `git pull` ohne `pip install` bleibt damit gefahrlos**; der Bot sagt beim
Start nur, mit welcher Zählweise er arbeitet.

### Muss der Bot-Hinweis in jedem Beitrag stehen?

Wenn die Bluesky-Biografie schon deutlich sagt, dass hier ein Bot schreibt, ist
`⚽ [Inoffizieller Bot]` über jedem Beitrag verschenkter Platz — rund 22 Zeichen
von 300:

```ini
[post]
bot_notice = auto
bot_notice_marker = Bot
```

| Wert | Bedeutung |
|---|---|
| `always` | immer (Vorgabe — so hat SkyRelay es immer gemacht) |
| `never` | nie |
| `auto` | nur, solange die Profilbeschreibung den Hinweis nicht selbst trägt |

Bei `auto` wird die Beschreibung **einmal je Lauf** geprüft und das Ergebnis ins
Protokoll geschrieben. Dabei übergeht SkyRelay die eigene Statuszeile: Die lautet
„🟢 **Bot** ist an", und eine Suche nach „Bot" fände sonst immer das selbst
Geschriebene statt dessen, was du in die Bio getippt hast.

Lässt sich das Profil nicht lesen, bleibt der Hinweis stehen. Dasselbe gilt im
Trockenlauf, der sich absichtlich nicht anmeldet — einen Haftungshinweis auf
Verdacht wegzulassen wäre der schlimmere der beiden Fehler.

### Wie die Quellenangabe aussieht

Welcher Teil der Zeile den Link trägt, entscheidet eine Vorlage. Was in
**[eckigen Klammern]** steht, wird zum Link; `{label}` ist die Beschriftung aus
`[post] source_label` bzw. `[feed] source_label`:

```ini
[post]
source_template = 🔗 [Quelle]: {label}
```

| Vorlage | Ergebnis (fett = anklickbar) |
|---|---|
| `🔗 [Quelle]: {label}` | 🔗 **Quelle**: WhatsApp-Kanal des Vereins |
| `🔗 [Quelle]` | 🔗 **Quelle** |
| `🔗 Quelle: [{label}]` | 🔗 Quelle: **WhatsApp-Kanal des Vereins** |

Die erste Zeile ist die Vorgabe. Bis Version 1.3 galt die dritte: Der Link hing
an der Beschriftung, und das Wort davor war toter Text. Die zweite Variante
spart rund 28 Zeichen — bei Blueskys Grenze von 300 durchaus spürbar.

Fehlt die Beschriftung, fällt der Doppelpunkt mit weg. Fehlen die eckigen
Klammern ganz, wird die ganze Zeile zum Link — eine Quellenangabe ohne Link wäre
sinnlos.

### Wo Kopfzeile, Quelle und Hashtags stehen

Bis dahin war das festgelegt: Kopfzeile und Quelle oben im ersten Beitrag, die
Hashtags unten im letzten. Der Abschnitt `[layout]` macht daraus eine
Entscheidung — eine Zeile je Baustein:

```ini
[layout]
#                  Beiträge ; Stelle ; Reihenfolge
prefix           = first ; top    ; 1
source           = first ; top    ; 2
match_hashtag    = last  ; bottom ; 1
standing_hashtag = last  ; bottom ; 2
```

| Spalte | Werte | Bedeutung |
|---|---|---|
| Beiträge | `first`, `last`, `all`, `none` | an welchen Beiträgen des Threads |
| Stelle | `top`, `bottom` | über oder unter dem Text |
| Reihenfolge | Zahl | wer zuerst kommt, wenn zwei an derselben Stelle landen |

Die Werte oben sind die Vorgaben und erzeugen genau das Aussehen, das SkyRelay
immer hatte. Einen Baustein ganz weglassen geht auf zwei Wegen: `none`
eintragen, oder seinen Inhalt leer lassen (`source_label =`).

Am bequemsten ist der Assistent unter Punkt 5 — er zeigt die Matrix und auf
Wunsch eine **Vorschau des fertigen Beitrags**, bevor irgendetwas gepostet wird:

```
── Beitrag 1 von 2 ──────────────────────────────
⚽ [Inoffizieller Bot]
🔗 Quelle: WhatsApp-Kanal des Vereins

Beispieltext, Teil 1. (1/2)

── Beitrag 2 von 2 ──────────────────────────────
Beispieltext, Teil 2. (2/2)

#DSCWOB #arminia
```

### Konfiguration prüfen

Ein falsch geschriebener Schlüssel wirkt einfach nicht — ohne Fehlermeldung, weil
das Programm dann still seine Vorgabe nimmt. Deshalb prüfen beide Bots die
Konfiguration auf Zuruf:

```bash
venv/bin/python skyrelay-feed.py --check-config
```

Gemeldet wird, was kein Programm liest (Tippfehler oder veraltet), was fehlt und
deshalb auf die Vorgabe zurückfällt, und was in `skyrelay.conf.example`
undokumentiert geblieben ist. Der Aufruf verbindet sich mit nichts, verändert
nichts und postet nichts; der Rückgabewert ist 0, solange es keine Probleme gibt.
Denselben Bericht zeigt der Assistent unter Punkt 7 — dort auch für Änderungen,
die noch nicht gespeichert sind.

### Fehlende Schlüssel nachziehen

Nach einem Update kennt die Vorlage Schlüssel, die in der eigenen Datei fehlen.
Sie lassen sich mitsamt ihren Erklärungen ergänzen — vorhandene Werte, Reihenfolge
und Kommentare bleiben unangetastet, es wird ausschließlich hinzugefügt:

```bash
./config.sh --add-missing
```

Der Aufruf zeigt zuerst, was ergänzt würde, und fragt nach. Vorher entsteht eine
Sicherung als `skyrelay.conf.bak`. Im Menü steht dasselbe unter Punkt 8.

Beim ersten Einrichten führt der Assistent durch dieselben Punkte wie zuvor:

| Zweck | Ablauf |
|---|---|
| **Sport mit Spielplan** | Liga und Verein werden **live bei OpenLigaDB gesucht** (kein Nachschlagen von Team-Nummern), die **Kürzeltabelle für die Hashtags wird vorbefüllt** — für die Fußball-Ligen 1–3 mit den gebräuchlichen Kürzeln, sonst mit klar als Vorschlag markierten Ableitungen (`?`). Neben Fußball stehen die weiteren gepflegten Ligen zur Wahl, etwa die DEL. |
| **Sport ohne Spielplan** | Für Sportarten, die OpenLigaDB nicht führt (Basketball, Handball-Liga): keine Spieltags-Erkennung, wechselnder Hashtag über `SKYRELAY_HASHTAG`. |
| **Anderer Zweck** | Für Vereine, Veranstaltungen, Projekte: wie oben, zusätzlich mit **neutral formulierten Vorgabetexten** statt Fußballsprache. |

In allen Fällen werden Beitragstexte, Profil-Statuszeile und Zeitfenster abgefragt,
auf Wunsch die Bluesky-Anmeldung geprüft und daraus die fertige `skyrelay.conf`
geschrieben. Einmal gepflegte Kürzel bleiben dabei erhalten — auch nach einem
Ligawechsel, damit Pokalgegner aus anderen Ligen weiterhin korrekt benannt werden. Ein erneuter Aufruf dient zum Ändern: Vorhandene Werte
werden als Vorgabe angeboten, und von der alten Datei wird eine Sicherung angelegt.

Wer lieber von Hand arbeitet, kopiert die kommentierte Vorlage:

```bash
cp skyrelay.conf.example skyrelay.conf
```

Für den Spieltags-Ticker sind mindestens `[bluesky] handle` und
`[source] channel_invite_link` nötig; für einen anderen Verein zusätzlich
`[team]` (OpenLigaDB-Suchbegriff und Team-Nummer) sowie die Kürzel unter
`[team_codes]`. Für die Instagram-Spiegelung genügt der Abschnitt `[feed]`
(Profil, Zweitkonto und optional ein eigenes Bluesky-Konto). Alle Abschnitte sind
in der Vorlage kommentiert, eine Übersicht steht im
[CheatSheet](CHEATSHEET-matchday.de.md).

Die eigene `skyrelay.conf` steht in `.gitignore` und gehört nicht ins Repository.
Mehrere Vereine parallel betreibst du über `SKYRELAY_CONFIG=/pfad/zur/datei.conf`.

Wer von einer älteren Fassung umsteigt, muss **nichts neu koppeln**: vorhandene
`dsc_ticker_*`-Dateien werden beim ersten Start automatisch übernommen.

Das **App-Passwort gehört niemals in eine Datei**, sondern in eine Umgebungsvariable —
je eine pro Bot, damit die Zuordnung eindeutig bleibt:

```bash
export BLUESKY_TICKER_APP_PASSWORD="xxxx-xxxx-xxxx-xxxx"; export BLUESKY_FEED_APP_PASSWORD="yyyy-yyyy-yyyy-yyyy"
```

Nutzen beide Bots dasselbe Konto, steht in beiden Variablen einfach dasselbe Passwort.

⚠️ **cron liest weder `~/.bashrc` noch `~/.profile`.** Für den automatischen Betrieb
gehören die Variablen **oben in die crontab** (`crontab -e`) — dort ohne
Anführungszeichen, sonst würden sie Teil des Werts:

```cron
BLUESKY_TICKER_APP_PASSWORD=xxxx-xxxx-xxxx-xxxx
BLUESKY_FEED_APP_PASSWORD=yyyy-yyyy-yyyy-yyyy
```

## Erste Kopplung mit WhatsApp

Einmalig und **interaktiv im Terminal** (nicht per cron):

```bash
SKYRELAY_FORCE=1 SKYRELAY_DRY_RUN=1 venv/bin/python skyrelay-matchday.py
```

Es erscheint ein QR-Code, den du im Handy unter *WhatsApp → Einstellungen →
Verknüpfte Geräte → Gerät hinzufügen* scannst. Praxistipp: Bildschirm hell stellen und
das Terminal stark vergrößern, sonst findet die Kamera zu wenig Kontrast. Alternativ
per Zahlencode koppeln — dazu `SKYRELAY_PAIR_PHONE=49xxxxxxxxx` ergänzen.

Ein Login über `web.whatsapp.com` im Browser hilft **nicht**: Das Programm ist ein
eigenes verknüpftes Gerät mit eigener Sitzung. Diese liegt danach in
`*_session.sqlite3` und wird bei allen weiteren Läufen wiederverwendet.

## Betrieb

Im Regelbetrieb genügt ein täglicher cron-Eintrag — ob heute überhaupt gespielt wird,
entscheidet das Programm selbst:

```cron
0 6 * * * BLUESKY_TICKER_APP_PASSWORD="xxxx-xxxx-xxxx-xxxx" /pfad/zu/SkyRelay/venv/bin/python3 /pfad/zu/SkyRelay/skyrelay-matchday.py >/dev/null 2>&1
```

Zwei häufige Stolpersteine: Pfade sind **groß-/kleinschreibungsabhängig**, und eine
Ausgabeumleitung (`>> skyrelay.log`) ist **nicht** nötig — das Programm schreibt sein
Protokoll selbst, sonst steht jede Zeile doppelt darin.

Läuft der Bot gerade?

```bash
pgrep -af skyrelay-matchday
```

Alle weiteren Betriebsarten (Testläufe, Nachholen verpasster Beiträge, Einzeltests)
stehen in **[CHEATSHEET-matchday.de.md](CHEATSHEET-matchday.de.md)**.

### Instagram-Spiegelung (`skyrelay-feed.py`)

Einmalig die Instagram-Sitzung des Zweitkontos anlegen:

```bash
venv/bin/instaloader -l dein_zweitkonto
```

Danach regelmäßig per cron aufrufen — das Programm überträgt, was seit dem
letzten Lauf neu ist:

```cron
*/15 * * * * BLUESKY_FEED_APP_PASSWORD="xxxx-xxxx-xxxx-xxxx" /pfad/zu/SkyRelay/venv/bin/python3 /pfad/zu/SkyRelay/skyrelay-feed.py >/dev/null 2>&1
```

Nutzt du für Instagram ein **anderes** Bluesky-Konto als für den Ticker, trägst du
es unter `[feed] bluesky_handle` ein und gibst die App-Passwörter getrennt an
(siehe unten).

**Testlauf.** Der Feed kennt dieselben Schalter wie der Ticker.
`SKYRELAY_DRY_RUN=1` fragt Instagram ab und lädt die Medien, veröffentlicht aber
nichts. `SKYRELAY_REPLAY=N` verarbeitet die neuesten N Beiträge, auch solche, die
schon auf Bluesky sind. Zusammen prüfen sie den ganzen Weg, auch wenn gerade
nichts Neues erschienen ist, etwa nach einem Update von instaloader:

```bash
SKYRELAY_REPLAY=5 SKYRELAY_DRY_RUN=1 venv/bin/python skyrelay-feed.py
```

Ohne `SKYRELAY_DRY_RUN=1` werden die N Beiträge wirklich noch einmal
veröffentlicht. Die Liste der übertragenen Beiträge bekommt dabei nur, was ihr
fehlt, sodass der nächste cron-Lauf nichts doppelt postet.

**Angeheftete Beiträge zählen mit.** Instagram liefert sie vor allen anderen,
auch wenn sie Monate alt sind. Bei `[feed] posts_to_check` wie bei
`SKYRELAY_REPLAY` gehen sie also von der Zahl ab: Mit drei angehefteten Beiträgen
prüft `posts_to_check = 5` nur die zwei neuesten. Deshalb ist die Vorgabe 10.

**Wenn Instagram das Zweitkonto sperrt.** Meldet Instagram `feedback_required`
(meist als `400 Bad Request`), `checkpoint_required` oder `challenge_required`,
liegt das meist am Konto — und jede weitere Anfrage verlängert die Sperre nur.
Dieselbe Antwort bekommt aber auch eine veraltete instaloader-Version, deren
Abfrage Instagram nicht mehr annimmt (siehe *Bekannte Einschränkungen*). Wird
auch ein frisches Konto sofort abgewiesen, liegt es daran: `./update.sh`. Der Feed schreibt dann ins Protokoll, was zu tun ist, und fragt
`[feed] block_pause_hours` Stunden lang (Vorgabe 12) nicht mehr an. Hält die
Sperre danach noch an, verdoppelt sich die Pause bis höchstens auf das
Vierfache. Aufheben lässt sie sich so:

1. Mit dem Zweitkonto in der Instagram-App oder im Browser anmelden, am besten
   aus demselben Netz wie der Server, und bestätigen, was Instagram verlangt
   („Das war ich", Code, neue Bedingungen).
2. Einen bis zwei Tage warten.
3. Die Sitzung neu anlegen: `venv/bin/instaloader -l dein_zweitkonto`

Wer danach nicht bis zum Ende der Pause warten will, löscht
`skyrelay_feed_pause.txt` (bzw. die Datei aus `[feed] pause_file`).

### Wächter: eine Nachricht, wenn etwas klemmt (`skyrelay-heartbeat.py`)

Meist läuft SkyRelay einfach. Wenn nicht, liegt es selten am Pi, sondern daran,
dass WhatsApp eine ältere Client-Version nicht mehr einlässt oder Instagram
anders antwortet. Bisher stand das nur im Protokoll. Der Wächter sagt es dir:

* als **Bluesky-Direktnachricht** vom Bot-Konto an dein eigenes Konto, mit dem,
  was passiert ist, und dem, was zu tun ist;
* über einen **Wächter von außen**: einen Check bei
  [healthchecks.io](https://healthchecks.io) oder einen
  [Uptime-Kuma](https://github.com/louislam/uptime-kuma)-Monitor vom Typ „Push“.
  Er schlägt von sich aus Alarm, wenn die Pings ausbleiben. Nur so erfährst du,
  dass der Pi selbst aus ist (Strom, SD-Karte, Netz).

Gemeldet wird nur, was sich ändert: ein Problem, solange es anhält alle 24 Stunden
eine Erinnerung, und die Entwarnung.

| Was | Woran erkannt |
|---|---|
| WhatsApp lässt den Client nicht mehr ein (`Client outdated`, 405) | Ereignis von neonize, schon bei der täglichen Probe |
| Gerät abgemeldet, Nummer gesperrt, Kopplung fehlt | Ereignisse von neonize |
| Ticker während des Spiels abgestürzt oder hängt | Statusdatei ohne Lebenszeichen, Prozess weg |
| WhatsApp-Verbindung länger gestört | Keep-alive bleibt aus, Verbindung getrennt |
| OpenLigaDB antwortet nicht (dann startet der Ticker am Spieltag nicht) | Fehler beim Abruf |
| Instagram sperrt das Abrufkonto (`feedback_required` …) | Fehlerart, mit Ende der Pause |
| Feed holt seit Stunden nichts | letzte erfolgreiche Abfrage zu alt |
| Bluesky-Anmeldung scheitert, ein Beitrag geht nicht raus | Fehler beim Anmelden bzw. Posten |
| Ticker oder Feed starten nicht mehr (cron) | letzter Start zu alt |
| Speicher fast voll | freier Platz unter `disk_min_mb` |

Einmal am Tag sieht der Wächter bei PyPI nach neuen Fassungen von **neonize** und
**instaloader** und nennt sie in seinen Meldungen, denn bisher war genau das
jedes Mal die Lösung. Installiert wird nichts: Ein neuer WhatsApp-Client gehört
erst geprüft (siehe [UPGRADE-TEST.md](UPGRADE-TEST.md)).

Bei neonize zählt dabei nicht die Versionsnummer, sondern die mitgelieferte
**whatsmeow**: Sie bestimmt, als welche Client-Version WhatsApp den Ticker sieht.
neonize 0.6.1 bis 0.10.0 bringen zum Beispiel genau die whatsmeow von 0.5.2 mit
(21.09.2026), 0.11.0 bis 0.12.4 alle die vom 16.11.2026. Ein Wechsel innerhalb
einer solchen Gruppe hilft gegen eine Abweisung also nicht. Der Wächter lädt
deshalb jede neue neonize-Fassung einmal herunter (rund 20 MB), liest die
whatsmeow-Fassung aus und meldet nur eine, die wirklich Neueres mitbringt.
`--status` zeigt den Vergleich.

**Die tägliche WhatsApp-Probe.** An spielfreien Tagen baut der Ticker keine
Verbindung auf und würde eine abgewiesene Client-Version erst am Morgen des
nächsten Spiels bemerken. Mit eingeschaltetem Wächter verbindet er sich
stattdessen einmal kurz, sucht den Kanal und trennt wieder. Es wird nichts
gepostet, und die Bio bleibt, wie sie ist. Das läuft im täglichen cron-Lauf
des Tickers mit und braucht keinen eigenen Eintrag. Von Hand:
`venv/bin/python skyrelay-matchday.py --probe`.

**Einrichten**, am einfachsten im Assistenten unter „7 · Wächter“:

1. `[heartbeat] enabled = true`, dazu `bluesky_recipient` (dein Konto) und/oder
   `ping_url`.
2. **Bluesky:** Absender ist eines deiner Bot-Konten (vorgegeben das des
   Tickers, `bluesky_sender` wählt ein anderes). Empfänger ist dein **eigenes,
   persönliches** Konto. An das Bot-Konto selbst geht es nicht, Bluesky kennt
   keinen Chat mit sich selbst. Ein weiteres Konto brauchst du nicht.
   * Das App-Passwort des Absenders muss **„Zugriff auf Direktnachrichten
     erlauben“**. Entweder legst du dafür ein eigenes an und trägst es als
     `BLUESKY_HEARTBEAT_APP_PASSWORD` ein, oder du ersetzt das bisherige
     Passwort des Bots durch eines mit diesem Recht. Es kann weiterhin posten,
     dann braucht es keine weitere Variable.
   * Mit deinem Konto **dem Bot folgen**, denn Bluesky nimmt Direktnachrichten in
     der Vorgabe nur von Konten an, denen du folgst.
3. **Wächter von außen**, einer von beiden:
   * **healthchecks.io** (nichts zu betreiben): einen Check anlegen, Zeitraum
     **15 Minuten**, Karenz **30 Minuten**, und dessen Ping-Adresse
     (`https://hc-ping.com/…`) eintragen. Unter *Integrations* festlegen, wie du
     benachrichtigt wirst (E-Mail, ntfy, Telegram, Signal, …). Steht etwas
     nicht in Ordnung, schickt SkyRelay die Beschreibung mit; sie steht dann
     im Protokoll des Checks.
   * **Uptime Kuma**: einen Monitor vom Typ „Push“ anlegen, Intervall
     **1200 Sekunden**, und die angezeigte Push-Adresse eintragen. Wie Kuma
     dich benachrichtigt, stellst du in Kuma ein. Kuma ist ein dauerhaft
     laufender Node.js-Dienst: Auf klassischem Webspace geht das meist nicht,
     wohl aber bei Hostern mit Node.js oder Docker und auf jedem kleinen VPS.

   Welcher Dienst es ist, erkennt SkyRelay an der Adresse. Wichtig ist nur, dass
   er **nicht auf dem Pi** läuft, sonst fällt er mit ihm aus.
4. Ausprobieren: `venv/bin/python skyrelay-heartbeat.py --test` schickt eine
   Testmeldung über beide Wege. `--status` zeigt, was er gerade melden würde,
   ohne etwas zu senden.
5. Per cron alle 15 Minuten starten. Das Passwort steht, wo auch die anderen
   stehen: in `~/.skyrelay.env` (eine Zeile `SCHLÜSSEL=wert`, wie im
   CheatSheet) oder oben in der crontab.

```cron
*/15 * * * * set -a && . $HOME/.skyrelay.env && set +a && /pfad/zu/SkyRelay/venv/bin/python3 /pfad/zu/SkyRelay/skyrelay-heartbeat.py >/dev/null 2>&1
```

   Für `--test` von Hand die Datei vorher laden:
   `set -a && . ~/.skyrelay.env && set +a`

Der Ticker muss dafür **täglich** starten (wie oben unter *Betrieb*). Fehlt sein
Start 36 Stunden lang, meldet der Wächter genau das.

**Nachtruhe des Feeds.** Läuft der Feed nur tagsüber, etwa `3 7-23 * * *`, zählen
die Ruhestunden nicht für `feed_stale_hours`. Sonst hieße es um 2 Uhr „seit
3 Stunden nicht gelaufen“. Die Laufzeiten liest der Wächter aus dem eigenen
crontab-Eintrag für `skyrelay-feed.py`; `[heartbeat] feed_hours = 7-23` legt sie
fest, falls das nicht klappt. `--status` zeigt, was gilt. Ruht auch der Wächter
selbst nachts, braucht der Check bei healthchecks.io denselben Zeitplan: dort den
Typ „Cron“ mit dem Ausdruck aus der crontab und der Zeitzone `Europe/Berlin`
wählen.

Die Bots schreiben ihren Zustand immer mit (`skyrelay_health.json`,
`skyrelay_feed_health.json`), auch ohne Wächter. Der Wächter selbst merkt sich in
`skyrelay_heartbeat_state.json`, was schon gemeldet ist, und protokolliert nach
`skyrelay-heartbeat.log`. Scheitert eine Direktnachricht, etwa wegen eines
falschen Passworts, versucht er es erst nach einer Stunde wieder, dann in
wachsenden Abständen bis zu sechs Stunden. So verbraucht er nicht die
Anmeldungen des Bot-Kontos.

---

## Dokumentation

| Datei | Inhalt |
|---|---|
| `README.de.md` | dieses Dokument (englisch: `README.md`) |
| `skyrelay-setup.py` | Einrichtungsassistent (erzeugt und ändert `skyrelay.conf`) |
| `skyrelay.conf.example` | kommentierte Vorlage aller Einstellungen |
| `skyrelay_common.py` | gemeinsame Bausteine beider Programme (Protokoll, Bilder, Video-Upload) |
| `skyrelay_config.py` | Konfiguration prüfen, anzeigen, nachziehen |
| `skyrelay_layout.py` | Aufbau der Beiträge, Zeichenzählung, Aufteilen |
| `skyrelay_i18n.py` | Übersetzungen der Bedienoberfläche |
| `skyrelay-heartbeat.py` | der Wächter: meldet Störungen per Bluesky-Direktnachricht und an healthchecks.io oder Uptime Kuma |
| `skyrelay_health.py` | Statusdateien, in die beide Bots schreiben, was geklappt hat und was nicht |
| `tools/i18n.sh` | Kataloge erzeugen, angleichen, übersetzen |
| `skyrelay-testlauf.py` | spielt echte Kanal-Nachrichten durch die Ticker-Pipeline, ohne zu veröffentlichen |
| `CHEATSHEET-matchday.de.md` | alle Umgebungsvariablen, Betriebsarten, Dateien, Fehlerbehebung (englisch: `CHEATSHEET-matchday.md`) |
| `CHANGELOG.de.md` | was sich geändert hat, das Neueste oben (englisch: `CHANGELOG.md`) |
| `UPGRADE-TEST.md` | was vor dem Wechsel auf eine neue neonize zu prüfen ist, und wie der letzte Wechsel lief |

## Bekannte Einschränkungen

* **`neonize` ist auf `0.12.4` festgelegt.** neonize bringt whatsmeow mit und
  damit die Client-Version, mit der es sich bei WhatsApp anmeldet. Alte
  Client-Versionen weist WhatsApp nach einigen Monaten mit
  `Client outdated (405)` ab, so geschehen mit `0.4.3.post0` am 07.11.2026.
  0.12.4 enthält whatsmeow vom 16.11.2026; die Schnittstellen, die der Ticker
  nutzt, sind dieselben wie in 0.5.2. Vor einem Wechsel die Sitzungsdatei
  sichern — das Datenbankschema ändert sich (siehe
  [UPGRADE-TEST.md](UPGRADE-TEST.md)).
* **Strg+C kann gelegentlich vom Go-Anteil abgefangen werden** (ab 0.4.x): Dann
  endet das Programm mit `Quit`, ohne aufzuräumen, und die Profil-Statuszeile
  bleibt auf „Bot ist an" stehen. Beobachtet wurde das einmal; im Regelfall läuft
  das Aufräumen normal. Zurücksetzen notfalls mit `SKYRELAY_PROFILE=off`. Im
  cron-Betrieb ohne Bedeutung — dort endet der Ticker regulär zum Tagesende.
* **Wiederholen und Nachholen können weniger Beiträge liefern als verlangt.**
  Bearbeitet oder löscht der Kanal einen Beitrag, bleibt eine unsichtbare
  Nachricht ohne Inhalt unter einer eigenen ServerID zurück.
  `SKYRELAY_REPLAY=5` holt die letzten fünf ServerIDs, überspringt solche leeren
  und spielt deshalb womöglich weniger als fünf Beiträge durch. (Bis neonize
  0.4.3 brachte so eine Nachricht das Programm zum Absturz.)
* **`instaloader` ist auf 4.16.1 festgelegt.** Instagram ändert immer wieder,
  wie Profile und Beiträge abgefragt werden, und nur wenige Versionen passen
  jeweils. Seit Anfang Oktober 2026 beantwortet Instagram die Abfrage älterer
  Versionen mit `feedback_required` — bei jedem Konto, auch bei einem frischen
  ([instaloader#2767](https://github.com/instaloader/instaloader/issues/2767)).
  Seit dem 02.11.2026 trifft das auch 4.16, sobald die Sitzung angemeldet ist
  ([instaloader#2792](https://github.com/instaloader/instaloader/issues/2792)).
  4.16.1 stellt die Abfragen wie die Instagram-Website. Vor einem Wechsel mit
  `SKYRELAY_DRY_RUN=1` prüfen, ob die neue Version die Beiträge noch findet.
* **Umfragen** werden übersprungen: Bluesky kennt dieses Format nicht.
* **Animierte Sticker** verlieren ihre Bewegung — übertragen wird das erste
  Einzelbild, weil Bluesky keine Animationen abspielt.
* **Sprachnachrichten** erscheinen als Video und haben damit keine sinnvolle
  Bildbeschreibung. Wer auf Barrierefreiheit Wert legt, sollte das bedenken.
* **Wellenform-Farbe:** `waveform_color` in `[audio]` nimmt ausschließlich
  ffmpeg-*Farbnamen* (`White`, `DodgerBlue`, …). Hex-Angaben wie `0x38BDF8`
  verwirft ffmpeg stillschweigend und zeichnet grün; SkyRelay warnt dann im
  Protokoll.
* **Videos** bis rund 100 MB; größere werden nicht übertragen (Bluesky-Grenze).
* **Nachgereichte Videos** landen als Antwort unter dem Beitrag, nicht im
  Beitrag selbst — Bluesky kennt kein nachträgliches Ändern von Beiträgen.
  Wird der Beitrag zwischenzeitlich gelöscht (etwa durch eine Bearbeitung im
  WhatsApp-Kanal), scheitert das Nachreichen und der Vorgang wird nach
  `video_retry_max_attempts` Versuchen verworfen.
* Mehrere Bilder in einem Beitrag: Bluesky nimmt höchstens vier.

## Risiken & Rechtliches

* **WhatsApp:** Der Zugriff erfolgt über einen inoffiziellen Client. Das verstößt
  gegen die Nutzungsbedingungen und kann zur **Sperrung der Nummer** führen. Nutze
  ausschließlich eine Nummer, deren Verlust dich nicht trifft — und niemals deine
  private. Dasselbe gilt sinngemäß für das Instagram-Zweitkonto.
* **Urheberrecht:** Du überträgst fremde Inhalte. Kläre für dich, ob du das darfst,
  und kennzeichne den Bot als inoffiziell (die Beiträge tragen dafür einen Hinweis
  samt Quellenangabe).
* **Keine Verbindung** zu Meta, Bluesky oder einem Verein. Marken und Namen werden
  ausschließlich beschreibend verwendet.
* **Ohne Gewähr:** Die Schnittstellen sind inoffiziell und können sich jederzeit
  ändern. Nutzung auf eigenes Risiko.

## Verwendete Projekte

SkyRelay ist im Wesentlichen Verdrahtung — die eigentliche Arbeit leisten diese
Projekte, denen der Dank gebührt:

| Projekt | Wofür | Lizenz |
|---|---|---|
| [neonize](https://github.com/krypton-byte/neonize) | Zugriff auf WhatsApp aus Python | Apache-2.0 |
| [whatsmeow](https://github.com/tulir/whatsmeow) | die WhatsApp-Umsetzung, auf der neonize aufbaut | MPL-2.0 |
| [atproto (Python SDK)](https://github.com/MarshalX/atproto) | Anbindung an Bluesky | MIT |
| [Instaloader](https://github.com/instaloader/instaloader) | Abruf von Instagram-Beiträgen | MIT |
| [Pillow](https://github.com/python-pillow/Pillow) | Bildbearbeitung und Komprimierung | HPND |
| [Requests](https://github.com/psf/requests) | HTTP-Aufrufe | Apache-2.0 |
| [Segno](https://github.com/heuer/segno) | QR-Code im Terminal für die Kopplung | BSD-3-Clause |
| [OpenLigaDB](https://www.openligadb.de) | freie Spielplandaten (Spieltag, Anstoß, Gegner) | Community-Projekt |

## Mitmachen

Verbesserungen sind willkommen — vor allem **Vereinskürzel**, die noch fehlen oder
unüblich sind. Dafür muss man nicht programmieren können: Ein Issue mit Team-Nummer
und Kürzel genügt. Wie das geht, steht in [CONTRIBUTING.md](CONTRIBUTING.md).

## Lizenz

[PolyForm Noncommercial License 1.0.0](LICENSE) — nichtkommerzielle Nutzung ist
frei, einschließlich Fanprojekten, gemeinnütziger Organisationen und
Bildungseinrichtungen. Der Copyright-Hinweis muss dabei erhalten bleiben.

**Kommerzielle Nutzung** — etwa durch Vereine als Wirtschaftsunternehmen,
Medienhäuser oder werbefinanzierte Angebote — erfordert eine gesonderte Lizenz.
Anfragen bitte über ein Issue in diesem Repository.

Hinweis: Das ist eine „source available"-Lizenz, keine Open-Source-Lizenz im Sinne
der OSI — die Einschränkung auf nichtkommerzielle Nutzung ist damit unvereinbar.
