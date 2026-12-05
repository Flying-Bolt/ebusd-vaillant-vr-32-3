# Messbelege

Alles hier ist an **einer** Anlage gemessen (Gastherme hinter VR 32/3, `SW=0121`, `HW=9802`,
zusammen mit einer Wärmepumpe als Hybridanlage). Die Zahlen sind kein Datenblatt, sondern
das, was dieses Gerät tatsächlich geliefert hat.

## 1. `Flame` ist die schärfste Quelle für „brennt der Kessel?"

Verglichen wurden drei unabhängige Quellen über **16,7 Stunden (502 Messpunkte)**:

| Quelle | Was sie misst | Ergebnis |
|---|---|---|
| `Flame` (dieses Register) | Flammensignal im Gerät | **Antwortquote 100 %** im Messzeitraum |
| Gaszähler | Durchfluss, optisch alle 5 Minuten | meldet **im Mittel 2,3 Minuten später** |
| Stromaufnahme | Leistung des Kessels | **untauglich**, siehe unten |

* `Flame` meldet den Start **im Mittel 2,3 Minuten früher** als der Gasdurchfluss.
* Am Ende hängt der Gaszähler deutlich nach: in einem Fall lief der Brenner sieben Minuten,
  der Zähler behauptete vierzehn (**rund 11 Minuten Nachlauf**).
* **Die Stromaufnahme taugt nicht als Brennerkennung.** Dieser Kessel zieht dauerhaft
  37–38 W Grundlast. Eine Schwelle bei 26 W liegt *darunter* — der Kessel gilt dann
  *immer* als „in Betrieb". Gemessen: 9 von 9 Messpunkten über der Schwelle bei
  gleichzeitig **null** Gasdurchfluss.

**Empfehlung:** `Flame` als erste Bedingung, Gasdurchfluss als Rückfallebene, Strom zuletzt.

> **Aber eine Altersprüfung gehört dazu.** Bleibt die Antwort des Geräts aus, behält der
> Datenpunkt seinen letzten Wert — ein „brennt" kann dann beliebig alt sein. Maßgeblich ist
> der echte Lesezeitpunkt vom Bus (bei ebusd: `lastup`). Bewährt haben sich vier
> Abfragezyklen als Grenze.

## 2. `CirPump` meldet 100, nicht 1

Beobachtet: Das Register steht morgens über ein festes Zeitfenster auf `100`, sonst auf `0`.
Der Wert `1` kommt bei diesem Gerät **nie** vor. Dieselbe Kodierung benutzt Vaillant in
`08.hmu.HW5103.csv` für `StatusCirPump` (`0=off;100=on`).

Gegenprobe über das Zeitprogramm im Systemregler (`CcTimer_<Wochentag>0`): Die Laufzeit der
Pumpe deckte sich auf die Minute mit dem programmierten Fenster — **nachdem** der Versatz der
Reglerinnenuhr herausgerechnet war (sie lief 60 Minuten vor). Wer Zeitprogramme aus dem
Regler anzeigt, sollte diesen Versatz prüfen, sonst erklärt er sich Abweichungen falsch.

## 3. Antwortverhalten

* Rund **85 %** der Abfragen kommen durch, der Rest läuft in `read timeout`.
* In einzelnen Messreihen lag die Quote bei 100 % — sie schwankt mit der Buslast.
* Nach einem `ebusctl reload` beginnt der Gerätescan von vorn: der Kreis liefert
  **etwa zwei Minuten lang keine Werte**.

## 4. Register, die antworten, aber Unsinn liefern

Nicht aufgenommen, weil die Werte nicht plausibel waren: Außenfühler (−60,44 °C),
Brennerstartzähler (konstant 0) und weitere Zähler der BAI-Reihe. Dass ein Register
*antwortet*, heißt bei diesem Gerät nicht, dass der Wert *stimmt*.
