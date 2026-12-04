# Force-Port von mpc-clip-bridge – Projektplanung

Ziel: mpc-clip-bridge läuft auf der Akai Force (MPC OS 3.10.1.12). Danach kann DrumGen sein Pattern auf Knopfdruck in den gerade ausgewählten Force-Clip schreiben (optional, zusätzlich zum Live-MIDI).

| Phase | Inhalt | Stand |
|---|---|---|
| 1 | Force-Profil aus `/usr/bin/MPC` ableiten | **erledigt** (offline geprüft) |
| 2 | Build und Lesetest auf der Force | **erledigt** (03.12.2026) |
| 3 | Schreibtest mit Undo | **erledigt** (03.12.2026), Speichern/Neuladen noch offen |
| 4 | DrumGen: „TO CLIP“ in den ausgewählten Clip | **erledigt** (DrumGen 1.3.0, 04.12.2026) |
| 5 | Upstream 1.3.0 übernommen: Launch/Stop, Szenen, Play/Stop | Profil erweitert (1.3.1), Hardwaretest offen |

## Ausgangslage

| Punkt | Stand |
|---|---|
| Gerät | Akai Force, MPC OS 3.10.1.12, SSH als root (192.168.178.54) |
| Binary | `/usr/bin/MPC` der Force (bleibt lokal, nie ins Repo) |
| Format | ELF32 ARM, hard-float, PIE, stripped, ~118 MB |
| Versionsnotiz | `3.10.1.12 (f088e9c8427)` |
| GNU Build ID | `1d93533452bc330028ca60b735b83a4be3e4ebbd` |
| Vorlage | Profil `gen1-3.10.1.12` (gleiche Architektur, gleiche Version) |

Die Bridge prüft beim Start Build-ID und drei Einhängestellen. Passt etwas nicht, bleibt sie inaktiv und öffnet keinen Socket.

## Phase 1 – Ergebnis

Die Force-Software ist aus denselben Quellen gebaut wie die Gen-1-Software. Deshalb:

- **Alle Struct-Offsets sind identisch mit Gen 1.**
- **Alle Vtables sind um genau −0xfe0 verschoben.**
- **Der Code ist bereichsweise verschoben:**

| Bereich (Gen 1) | Verschiebung |
|---|---|
| bis ca. 0x01ad… | −0x40 |
| 0x01fd… bis 0x0206… | −0x400 |
| 0x026f… bis 0x0272… | −0x3d8 |
| 0x02d6… | −0x438 |

Die Werte wurden aber nicht einfach verschoben übernommen: Jeder einzelne wurde in der Force-Binary nachgewiesen.

| Was | Wie geprüft |
|---|---|
| Build-ID | aus `.note.gnu.build-id` |
| 3 Hooks | Prolog-Bytes stimmen, keine PC-relativen Befehle; Destruktor-Hook = Vtable-Slot 0 + 4; UI-Hook = Sprungziel aus `JuceOutboundQueueRunner<PerThreadQueues>` Slot 2; Tiefenzähler bei +0xf0 |
| 16 Vtables | über RTTI-Namen (`_ZTS…`) und Relokationen, inkl. `Sequencer` und `ClipPlayers` |
| Clip-Funktionen | `state`, `lookup`, `create`, `track` = Vtable-Slots 4/6/10/20 von `MpcClipLanes` |
| `CommandFactory` | MPC ruft sie selbst mit `clip + 0x3b8` auf (Event-Owner bestätigt) |
| Set-Length-Befehle | MPCs eigene Aufrufe übergeben `track + 0x468` (Spurname) bzw. Track und Länge |
| Noten-Konstruktor | schreibt Typ 3 (+8), Velocity-Float (+0x10), Länge (+0x28), Note (+0x30), Wahrscheinlichkeit (+0x32) |
| RB-Tree-Helfer | `lower_bound` vergleicht 64-Bit-Tick bei Node+0x10; Erase-Funktionen löschen 0x48-Byte-Knoten |
| Root/Lanes | Root speichert Lanes bei +0x78c, Projekt bei +0x26c; Lanes-Konstruktor belegt +0x178/+0x17c/+0x180/+0x184/+0x1a8/+0x1b8/+0x1bc/+0x1c0 wie Gen 1 |
| Projekt | Auswahl bei +0x1b4/+0x1b8/+0x1bc, Sequenz +0xe4, aktuelle Spur +0xa0 |
| PluginProgram | `PluginDescription` (Plugin-Name) bei +0x1c50 im Kopier-Konstruktor |
| Sequenz/Track | Sequenzlänge (int64) bei +0x1a8; Track-Loop-Modus +0x508, Länge +0x510 |
| POS | `getNowTick` liest Clock +0x400 → +0xa8; ClipPlayers-Funktionen; Sequencer-Felder in dessen Methoden vielfach genutzt |

Nur aus Gen 1 übernommen, nicht einzeln nachgewiesen: Track-Loop-Schalter (+0x518) und die tieferen Transport-/Tempo-Felder von `POS`. Beides wird nur gelesen und angezeigt; ein Fehler dort ergäbe falsche Zahlen, keinen Absturz.

Ergebnis: Eintrag `force-3.10.1.12` in `src/profiles.c`, Tests in `test/test_profiles.c` (3 Profile, alle bestanden).

## Erweiterung 1.3.1 (Upstream 1.3.0)

Neue Profilwerte, alle in der Force-Binary nachgewiesen:

| Feld | Force | Nachweis |
|---|---|---|
| `rva_lanes_launch_clip` | `0x01026f4c` | `MpcClipLanes`-Vtable Slot 16 |
| `rva_lanes_launch_row` | `0x01025d38` | Slot 35 |
| `rva_lanes_stop_track` | `0x01026150` | Slot 36 (liest Spurliste +0x1bc) |
| `rva_lanes_stop_all` | `0x01026384` | Slot 37 |
| `rva_seq_play` | `0x0200b46c` | Funktionsanfang, 9 Aufrufer, liest Playback +0x3ec |
| `rva_seq_stop` | `0x0200914c` | Funktionsanfang, 32 Aufrufer, 3 Argumente |
| `rva_playback_stop` | `0x02023458` | Wrapper (r2 = 0) auf die Stop-Funktion, 22 Aufrufer |
| Track-Farbe / Szenen | wie Gen 1 | Offsets im Lanes-Code (Stride 136 = `add #0x88`) |

`FOCUS` ist nicht portiert (Singleton von `juce::ModalComponentManager` nicht gefunden) und antwortet `ERR focus_unavailable`. Für Clip-Steuerung wird es nicht gebraucht.

Hardwaretest 1.3.1:

```
./mpc-clip-ctl hello        # caps=...,pos,meta,launch,transport (ohne focus)
./mpc-clip-ctl scenes
./mpc-clip-ctl launch 3 2   # Clip-Zeile 3 auf Spur 3 (quantisiert)
./mpc-clip-ctl launch 4     # ganze Szene 4
./mpc-clip-ctl stop 2
./mpc-clip-ctl stop-all
./mpc-clip-ctl play-toggle
```

## Testergebnis auf der Force (03.12.2026)

Projekt „BassHouse“ (7 Spuren, Drumspur „BassHouse Kit“ = Spalte 2):

- `hello`: `fw=3.10.1.12 caps=…,pos ready=1 cols=7 rows=9`
- `tracks`: alle 7 Spuren mit richtigem Namen und Typ (6 × audio, 1 × drum)
- `list`: 40 Clips, Notenzahlen und Längen plausibel (Drum-Clips 9/26/19 Noten)
- `read 2 4`: 26 Noten, Kick (Note 40 = Pad A05) auf jeder Viertel
- `pos`: `playing=1 bpm=126.00 ts=4/4`, Playhead aller laufenden Clips
- `write 2 1 40 0 127 240`: neuer Clip „BassHouse Kit 1“, Note auf 1.1 Pad A05; zweimal Undo entfernt Note und Clip
- `set-len 2 1 3840`: LOOP LENGTH wird 1 Takt; Antwort `len=7680`, weil `clip_extent` das Maximum aus Clip-Länge (2 Takte) und Loop-Ende meldet
- `clear 2 1`: Clip geleert

Hinweise für Phase 4: Note 36 = Pad A01. `WRITE` ist additiv (doppeltes Schreiben stapelt Noten), DrumGen nutzt deshalb `REPLACE`.

## Phase 2 – Build und Lesetest auf der Force

### Bauen

1. Repo-Inhalt in ein eigenes GitHub-Repo hochladen (Vorschlag: `lunarscraper/mpc-clip-bridge`).
2. Actions laufen automatisch (`.github/workflows/build.yml`): Tests, armv7-Build, fertiger Installationsordner.
3. Artefakt `MPC-Clip-Bridge-1.2.0-mpc-armv7` herunterladen und entpacken. Darin liegt der Ordner `MPC-Clip-Bridge-1.2.0`.

### Installieren (PowerShell am PC)

Vorher auf der Force das Projekt speichern.

```powershell
scp -r MPC-Clip-Bridge-1.2.0 root@192.168.178.54:/tmp/
ssh -t root@192.168.178.54 "sh /tmp/MPC-Clip-Bridge-1.2.0/install.sh"
```

Den Installer mit `y` bestätigen. Die Force-Software startet neu. Danach ein Projekt öffnen.

### Nur lesen

```powershell
ssh root@192.168.178.54 "/data/mpc-addins/clip-bridge/mpc-clip-ctl hello"
ssh root@192.168.178.54 "/data/mpc-addins/clip-bridge/mpc-clip-ctl tracks"
ssh root@192.168.178.54 "/data/mpc-addins/clip-bridge/mpc-clip-ctl list"
ssh root@192.168.178.54 "/data/mpc-addins/clip-bridge/mpc-clip-ctl read 0 1"
ssh root@192.168.178.54 "/data/mpc-addins/clip-bridge/mpc-clip-ctl pos"
```

Erwartet:

- `hello` → `OK proto=2 fw=3.10.1.12 caps=…,pos … ready=1`
- `tracks` → deine Spuren mit richtigen Namen und Plugin-Namen
- `list` → Clips; die Notenzahl passt zu einem Clip, den du kennst
- `read 0 1` → die Noten aus Spur 1, Clip-Zeile 1 (Zählung ab 0: Spur 1 = `0`, Zeile 0 = Main)
- `pos` bei laufendem Transport → `playing=1`, richtige BPM, Ticks laufen hoch

Fehlerbilder:

- `connect` schlägt fehl → die Bridge hat sich nicht scharf geschaltet (Profil passt nicht). Nichts kaputt, Force läuft normal. Bitte melden.
- `ready=0` → noch kein Projekt geladen.
- Force hängt oder stürzt ab → Notbremse (unten), dann melden.

### Notbremse

```powershell
ssh root@192.168.178.54 "touch /data/mpc-addins/clip-bridge/disabled && systemctl restart acvs"
```

Komplett entfernen:

```powershell
ssh -t root@192.168.178.54 "sh /data/mpc-addins/clip-bridge/uninstall.sh"
```

## Phase 3 – Schreibtest

Auf einer leeren Testspur (Beispiel: Spur 8 = `7`, Clip-Zeile 1):

```powershell
ssh root@192.168.178.54 "/data/mpc-addins/clip-bridge/mpc-clip-ctl write 7 1 36 0 100 240"
```

1. Note erscheint im Clip (Grid-Ansicht).
2. Undo auf der Force: Note verschwindet.
3. `set-len 7 1 3840` (1 Takt), `delete`, `clear` ausprobieren.
4. Projekt speichern, neu laden: Clip ist erhalten.

## Phase 4 – DrumGen schreibt Clips (optional)

Entscheidungen von Christian:

- Erstes Plugin: **DrumGen**.
- Ziel: **der gerade ausgewählte Clip** (`HELLO` liefert `sel_col`/`sel_row`).

Plan:

- Kleine Client-Bibliothek (`clipbridge_client.c`): Verbindung, `HELLO`, `REPLACE` mit `if_epoch`.
- Socket-Kommunikation nur in einem Hintergrund-Thread, nie im Audio- oder UI-Callback.
- Taste „TO CLIP“ in DrumGen: aktuelles Pattern aller Spuren ersetzt den Inhalt des ausgewählten Clips (ein Undo-Schritt). Clip-Länge wird auf die Pattern-Länge gesetzt.
- Ist die Bridge nicht installiert oder nicht bereit, bleibt die Taste ausgegraut. DrumGen läuft wie bisher.
- Aufbau auf dem MPC Plugin SDK (open-mpc/mpc-vst-plugins). Dafür wird das aktuelle DrumGen-Repo gebraucht.

Offene Frage für Phase 4: Welche Note gehört zu welcher DrumGen-Spur? Vermutlich die Noten, die DrumGen schon heute per MIDI sendet.

## Regeln

- Keine Firmware, keine MPC-Binaries, keine Dumps ins Repo. Nur Adressen und kurze Prolog-Signaturen.
- Deployment auf die Force nur durch Christian, nach dem Sichern.
