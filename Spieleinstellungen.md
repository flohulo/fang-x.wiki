## Spieleinstellungen & Parameter‐Handbuch

Dieses Handbuch erklärt alle Parameter der Spielvorbereitung in **Fang X** im Detail, inklusive Standardwerten, Empfehlungen und Taktiktipps für X und die Detektive.

---

## Inhaltsverzeichnis

- [Spieldauer](#spieldauer)
- [Vorsprung](#vorsprung)
- [Reveal-Intervall](#reveal-intervall)
- [Sichtradius](#sichtradius)
- [Fangradius](#fangradius)
- [Spielgebiet](#spielgebiet)
- [Bonusmission](#bonusmission)
- [Empfohlene Presets](#empfohlene-presets)

---

### Spieldauer
* **Parameter:** `game.durationMinutes`
* **Einheit:** Minuten
* **Standardwert:** `30`
* **Bereich:** 5 bis 480 Minuten

#### Was bewirkt die Einstellung?
Die Spieldauer bestimmt die gesamte reguläre Rundenzeit ab dem Ende des Countdowns. 
* **Sieg für X:** Schaffen es die Detektive nicht, X innerhalb der Spieldauer zu fangen, gewinnt X die Runde.
* **Sieg für Detektive:** Die Detektive müssen X vor Ablauf dieser Zeit im Fangradius stellen.

#### Taktiktipp:
* Für schnelle Runden zu Fuß in einem Park reichen **15–20 Minuten**.
* Für größere Runden durch Stadtteile sind **30–45 Minuten** ideal.

---

### Vorsprung
* **Parameter:** `game.headStartMinutes`
* **Einheit:** Minuten
* **Standardwert:** `0` (oder `2` bei Vorbereitung)
* **Bereich:** 0 bis 30 Minuten

#### Was bewirkt die Einstellung?
X darf sich direkt nach dem Start bewegen, während alle Detektive am Treffpunkt/Startpunkt warten müssen. Die Detektive sehen in dieser Phase noch keine Karte und keinen Standort von X.

#### Taktiktipp:
* **0 Minuten:** Wenn alle bereits räumlich getrennt starten oder sich spontan verteilen.
* **2–5 Minuten:** Dringend empfohlen, wenn alle Spieler am selben Ort starten, damit X eine reelle Chance hat, zu entkommen und erste Deckung zu finden.

---

### Reveal-Intervall
* **Parameter:** `reveal.intervalMinutes`
* **Einheit:** Minuten
* **Standardwert:** `3`
* **Bereich:** 0.5 bis 30 Minuten

#### Was bewirkt die Einstellung?
In diesem Takt wird der Aufenthaltsort von X automatisch für alle Detektive auf der Karte aktualisiert (Ping / Sichtung).

#### Taktiktipp:
* **Kürzeres Intervall (1–2 Min.):** Macht die Jagd für Detektive deutlich einfacher und dynamischer.
* **Längeres Intervall (4–5 Min.):** Gibt X mehr Spielraum für Täuschungen und Richtungswechsel, fordert Detektive zu kluger Vorhersage und Einkesselung auf.

---

### Sichtradius
* **Parameter:** `reveal.revealRadiusMeters`
* **Einheit:** Meter
* **Standardwert:** `5`
* **Bereich:** 0 bis 5000 Meter

#### Was bewirkt die Einstellung?
Der Sichtradius bestimmt die Unschärfe der Sichtung auf der Karte. 
* Bei `5 m` (Standard) sehen Detektive quasi den exakten Aufenthaltsort von X beim letzten Ping.
* Bei einem höheren Wert (z. B. `50 m` oder `100 m`) wird auf der Karte ein transparenter Kreis eingezeichnet. Detektive wissen nur, dass sich X irgendwo innerhalb dieses Kreises befand.

#### Taktiktipp:
* **5 m:** Ideal für offenes Gelände oder Parks.
* **50–100 m:** Perfekt für verwinkelte Altstädte, Einkaufszentren oder Wälder, um das Versteckspiel noch spannender zu machen.

---

### Fangradius
* **Parameter:** `catch.radiusMeters`
* **Einheit:** Meter
* **Standardwert:** `30`
* **Bereich:** 5 bis 1000 Meter

#### Was bewirkt die Einstellung?
Gibt an, wie nah ein Detektiv per GPS an X herankommen muss, damit in der App der Fang-Button gedrückt werden kann bzw. der Fangversuch gewertet wird.

#### Warum mindestens 20–30 Meter?
Handy-GPS hat im Freien eine typische Ungenauigkeit von ca. 5 bis 15 Metern (in Häuserschluchten teils mehr). Ein Fangradius von 30 Metern stellt sicher, dass Detektive, die X mit den Augen sehen und in Ruf-/Sprintweite sind, nicht durch GPS-Jitter am Fangen gehindert werden.

---

### Spielgebiet
* **Parameter:** `map.playAreaRadiusMeters`
* **Einheit:** Meter
* **Standardwert:** `700`
* **Bereich:** 100 bis 20.000 Meter

#### Was bewirkt die Einstellung?
Definiert den maximalen Aktionskreis um den Startpunkt der Runde. 
* Alle Spieler (insbesondere X) müssen sich innerhalb dieses Kreises bewegen.
* **Strafe für X:** Verlässt X das Spielgebiet, schlägt die Anti-Cheat-Regel an: X's exakter Live-Standort wird permanent in Echtzeit an alle Detektive übertragen, bis X in das Gebiet zurückkehrt!

---

### Bonusmission
* **Parameter:** `objective.enabled`
* **Typ:** Checkbox (Ein / Aus)
* **Standardwert:** Aus

#### Was bewirkt die Einstellung?
Aktiviert eine geheime Zusatzmission für X:
1. X kann während des Spiels auf der Karte ein öffentliches Zwischenziel setzen (z. B. einen Brunnen, eine Statue oder eine markante Parkbank).
2. Erreicht X dieses Ziel (auf 50 Meter genau), wird die nächste fällige Standort-Aufdeckung einmalig um **2 Minuten nach hinten verschoben**.
3. **Risiko & Belohnung:** X muss sich zu einem vorher festgelegten Ort bewegen, wird dafür aber mit wertvoller Tarnzeit belohnt.

---

## Empfohlene Presets

| Modus | Spieldauer | Vorsprung | Intervall | Sichtradius | Fangradius | Gebiet |
|---|---|---|---|---|---|---|
| **Klassisch (Default)** | 30 Min. | 2 Min. | 3 Min. | 5 m | 30 m | 700 m |
| **Park-Sprint (schnell)** | 15 Min. | 1 Min. | 2 Min. | 5 m | 25 m | 350 m |
| **City-Stealth (groß)** | 45 Min. | 3 Min. | 4 Min. | 50 m | 35 m | 1200 m |
