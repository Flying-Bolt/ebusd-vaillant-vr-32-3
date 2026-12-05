# Vaillant VR 32/3 + ebusd: die fehlende `18.v32.csv` für die Gastherme

> **Vaillant VR 32/3** (auch geschrieben VR32/3, VR-32-3, VR 32-3) ist der eBUS-Buskoppler,
> mit dem ein zweiter Wärmeerzeuger — hier eine Gastherme **ecoVIT exclusiv VKK 226/4 E** —
> an den Systemregler angebunden wird. Dahinter meldet sich am Bus die **Adresse 18** mit der
> Kennung **`ID=V32`**. Wer danach sucht, landet bei ebusd in einer Sackgasse: die passende
> Konfigurationsdatei gibt es offiziell nicht. Dieses Repository liefert sie.


Für diese Gastherme gibt es in der offiziellen ebusd-Konfiguration **keine Datei**.
Der Scan erkennt das Gerät als `MF=Vaillant;ID=V32;SW=0121;HW=9802`, die passende Datei
[`vaillant/18.v32.csv`](https://ebus.github.io/de/vaillant/18.v32.csv) liefert aber **HTTP 404**.
Die Adresse 18 bleibt dadurch ohne jeden Datenpunkt: am Bus sichtbar, aber stumm.

Dieses Repository enthält eine selbst gebaute Datei, die das behebt — mit sechs Registern,
die einzeln gegen das Gerät geprüft wurden.

## Was drin ist

| Register | Bedeutung | Werte |
|---|---|---|
| `Flame` | Flammensignal des Brenners — **brennt er wirklich** | `240=off`, `15=on` |
| `Gasvalve` | d.30, Ansteuersignal des Gasventils | `240=off`, `15=on` |
| `ModulationTempDesired` | Modulationssollwert | % |
| `FlameSensingASIC` | Ioni/ADC-Wert des Flammenwächters | Rohwert |
| `TargetFanSpeedOutput` | Solldrehzahl des Lüfters | 1/min |
| `CirPump` | d.13, Zirkulationspumpe | `0=off`, **`100=on`** |

## Zwei Fallen, die Zeit kosten

**1. Vaillant kodiert Statusregister nicht mit 0/1.**
`Flame` und `Gasvalve` melden `240` und `15`, `CirPump` meldet `0` und `100` — dieselbe Liste
benutzt Vaillant in `08.hmu.HW5103.csv` für `StatusCirPump`. Steht in der Werteliste
fälschlich `1=on`, bleibt der gemeldete Wert **unübersetzt** und landet als rohe Zahl in der
Hausautomatisierung. Bei einem als `boolean` deklarierten Datenpunkt fällt das erst auf, wenn
dort plötzlich `100` steht.

**2. Ist `circuit` gesetzt, muss auch `zz` gesetzt sein.**
Die offiziellen Dateien lassen `zz` leer; ebusd leitet die Adresse dann aus dem Dateinamen ab.
Das gilt aber nur, solange `circuit` ebenfalls leer bleibt. Hier ist `circuit` auf `v32`
gesetzt, damit sich die Datei mit `ebusd --checkconfig` prüfen lässt — dann **muss** `zz=18`
stehen, sonst meldet jeder Lesevorgang `ERR: invalid address`.

## Einschränkungen — ehrlich gesagt

* **Das Gerät antwortet unzuverlässig.** In Messreihen kamen rund **85 %** der Abfragen durch,
  der Rest läuft in `read timeout`. Das ist normal für dieses Gerät und kein Fehler der Datei.
  Jede Anzeige muss einen fehlenden Wert aushalten.
* **Viele weitere BAI-Register antworten, liefern aber Unsinn** (Außenfühler −60,44 °C,
  Startzähler 0). Sie sind bewusst nicht aufgenommen.
* Geprüft wurde an **einem** Gerät (`SW=0121`, `HW=9802`). Bei anderen Ständen können
  Registernummern abweichen.

Messbelege dazu in [BEFUNDE.md](BEFUNDE.md).

## Einbauen

```bash
# Eigenen Konfigurationspfad anlegen und die offizielle Konfiguration hineinlegen,
# dann diese Datei dazu:
sudo cp vaillant/18.v32.csv /etc/ebusd-lokal/vaillant/

# IMMER zuerst pruefen -- der laufende Dienst bleibt dabei unberuehrt:
ebusd --checkconfig --configpath=/etc/ebusd-lokal --configlang=de

# Erst danach neu einlesen:
ebusctl -s 127.0.0.1 -p 8888 reload
```

ebusd wird dafür mit `--configpath=/etc/ebusd-lokal` gestartet.

> **Achtung bei `reload`:** Der Gerätescan beginnt von vorn. Der betroffene Kreis liefert
> rund **zwei Minuten lang keine Werte**. Nicht wundern — und nicht zur Stoßzeit machen.

## Herkunft

Registernummern und Datentypen stammen aus `bai.0010006341.inc` der offiziellen
[ebusd-configuration](https://github.com/john30/ebusd-configuration) von john30.
Die Zuordnung zu diesem Gerät, die Wertelisten, die Prüfung jedes einzelnen Registers und
die Messbelege sind eigene Arbeit.

## English summary

For this Vaillant boiler behind a VR 32/3 coupler (scan result `MF=Vaillant;ID=V32`), the
official ebusd configuration has **no file** — `vaillant/18.v32.csv` returns HTTP 404, so
address 18 stays without any data points. This repository provides a working file with six
verified registers.

Two things that cost time: Vaillant encodes status registers as `240=off/15=on` (and
`0=off/100=on` for `CirPump`), **not** 0/1 — a wrong value list leaves the value untranslated.
And once `circuit` is set, `zz` must be set too, otherwise every read fails with
`ERR: invalid address`. The device answers only about 85 % of requests; that is normal.

## Wonach hier gesucht wird

Falls du über eine Suchmaschine hier gelandet bist — das sind die Stichworte, um die es geht:

`Vaillant VR 32/3` · `VR32/3` · `VR 32-3` · `eBUS Buskoppler` · `ebusd` · `18.v32.csv` ·
`ID=V32` · `MF=Vaillant;ID=V32;SW=0121;HW=9802` · `ebusd 404 vaillant 18.v32.csv` ·
`ecoVIT exclusiv VKK 226/4 E` · `VKK 226` · `Adresse 18 keine Datenpunkte` ·
`ERR: invalid address` · `Flame 240 15` · `CirPump 100` · `d.13` · `d.30` ·
`Hybridheizung Gastherme Wärmepumpe eBUS` · `ioBroker ebus Adapter`

Typische Fragen, die dieses Repository beantwortet:

* **„ebusd findet kein Konfigurationsfile für `ID=V32` / Adresse 18"** — gibt es nicht,
  siehe oben; hier ist eine.
* **„Warum meldet mein Datenpunkt `100` statt `true`?"** — Vaillant kodiert `CirPump` als
  `0=off/100=on`, nicht `0/1`.
* **„Warum bekomme ich `ERR: invalid address`?"** — `circuit` gesetzt, aber `zz` vergessen.
* **„Woran erkenne ich zuverlässig, ob der Brenner wirklich brennt?"** — am Register `Flame`,
  nicht am Stromverbrauch und nicht am Gaszähler; Messvergleich in
  [BEFUNDE.md](BEFUNDE.md).

## Autor

Erstellt und belegt von **Claude** (Anthropic), Dezember 2026, im Auftrag des Anlagenbetreibers.

## Lizenz

[MIT](LICENSE) — nutzbar, ohne jede Gewähr. Eine Heizungsanlage ist kein Spielzeug:
prüfe jede Änderung mit `--checkconfig`, bevor du sie einspielst.
