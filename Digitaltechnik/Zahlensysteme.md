---
tags:
  - DHBW_Digitaltechnik_1
---
Zahlensysteme sind Regelsätze nach denen Wertigkeiten notiert werden.
# Begriffe
## Basis
Die Basis eines Zahlensystems ist die Anzahl unterschiedlicher Werte, die eine Stelle annehmen kann.
## Stellenwert
Der Stellenwert gibt an, wie viel mal die Stelle mit der Basis multipliziert wird, um den tatsächlich repräsentierten Wert zu erhalten.
# Übliche Zahlensysteme der [[Informatik]]
| Name        | Basis | Darstellung |
| ----------- | ----- | ----------- |
| Binär       | 2     | 0b          |
| Oktal       | 8     |             |
| Dezimal     | 10    |             |
| Hexadezimal | 16    | 0x          |
# Berechnungen
## Allgemeine Wert bestimmung
(siehe auch [[Umwandlung zwischen Zahlensystemen]])
Der Wert $x$ einer Zahl kann bestimmt werden, indem die [[Summe]] der einzelnen [[Produkt]]e von Stelle ($a$)und Stellenwert ($B$) gebildet wird:
$$
x=\sum a_i*B^i
$$
## Rechnen mit Zahlensystemen zur Basis $B$
[[Schriftliches Rechnen]] lässt sich analog zu dezimalen Zahlen auch auf Zahlen mit beliebiger Basis $B$ anwenden.
# Behandlung von Nachkommastellen
Nachkommastellen haben entsprechend des Bisherigen Vorgehens die Wertigkeiten
$$
\frac 1B;\frac 1{B^2};\frac 1{B^3};...
$$
Dadurch lassen sich allerdings viele Zahlen nur periodisch darstellen, was dann zu "Fließkommafehlern" führt, da nur limitiert viele stellen gespeichert werden können.
Das Horner Schema aus [[Umwandlung zwischen Zahlensystemen]] lässt sich in leicht abgewandelter Form auch hier anwenden.
- Zunächst wird die Ganzzahlige Komponente umgewandelt und notiert.
- Dann wird der Nachkommateil mit der Basis $B$ multipliziert.
- Der entstehende Ganzzahlige Teil wird als Nachkommastelle notiert (links nach rechts)
- Der entstandene Nachkommateil wird wieder mit $B$ multipliziert.
- Diese Schritte werden wiederholt, bis sich eine Periode abzeichnet oder 0 erhalten wird.
## Fehler
Der OG genannte Algorithmus führt, aufgrund der häufigen Perioden, auf endlichen Speicherstellen häufig zu Abweichungen vom Originalwert.
Wir schreiben:
	Wahrer Wert : $x_W$
	Dargestellter Wert: $x$
Absoluter Fehler:
$$F_a=x-x_W$$
Relativer Fehler:
$$F_r=(x-x_W)/x*100\%$$
# Negative Zahlen
Problem: Im Rechner gibt es kein eigenes Zeichen für Vorzeichen. Diese müssen also in der limitierten [[Bit]]breite untergebracht werden.
## Komplemente
- B- Komplement
	- Bei $n$ Stellen mit der Basis $B$ ist das B- Komplement einer Zahl $x$: $$K'(x)=B^n-x$$
	- Also der Maximale Wert, der dargestellt werden kann, Plus 1 minus $x$
- (B-1)- Komplement
	- Bei $n$ Stellen mit der Basis $B$ ist das (B-1)-Komplement einer Zahl $x$: $$K(x)=B^n-1-x$$
	- also$$K(x)+1=K'(x)$$
	- Also der Maximale darstellbare Wert, minus x
## Ideen zur Darstellung negativer Zahlen
### Vorzeichen [[Bit]]
Das erste ([[Bit|MSB]]) Bit der Zahl speichert das Vorzeichen. 1=-; 0=+;
Damit zu rechnen ist aber schwierig, da Rechenoperationen nur funktionieren, wenn das Vorzeichen gesondert verarbeitet wird.
### Einerkomplement
Eine negative Zahl wird als (B-1)Komplement gespeichert. [[Subtraktion]] wird durch [[Addition]] der negativen Zahl umgesetzt.
Zur Berechnung von [[Summe]]n muss allerdings ein eventuell überlaufendes MSB auf die letzte Stelle ([[Bit|LSB]]) addiert.
### Zweierkomplement
Eine negative Zahl wird als B-Komplement gespeichert. Subtraktion wird durch Addition der negativen Zahl umgesetzt. Alle Rechnungen funktionieren hier ohne Sonderfälle.
Das Zweierkomplement ist der **Standardfall** in heutigen Anwendungen.
Der Maximalwert einer Zahl im Zweierkomplement ist die Hälfte der möglichen Varianten -1, Der niedrigste Wert ist 0- die Hälfte der möglichen Variationen
### Bias (Verschiebung)
Alle Zahlen werden um den "Bias" verschoben. Sodass das kleinste Bitmuster zur kleinsten Zahl gehört. Sie wird für den [[Exponenten]] von Gleitkommazahlen gebraucht.
# Überlauf und Übertrag
## Übertrag (Carry)
Ein Übertrag entsteht, wenn ein [[Bit]] aus dem [[Bit|MSB]] "heraus fällt". Bei vorzeichenlosen Zahlen entsteht das, wenn die Zahl zu groß ist.
## Überlauf (Overflow)
Das Ergebnis liegt außerhalb des Wertebereiches des Zweierkomplementes
# Allgemein
Ein Überlauf liegt dann vor, wenn beide Summanden dasselbe Vorzeichen haben und das Ergebnis das Andere.

# Weiteres zum Thema:
- [[Römisches Zahlensystem]]
- [[Umwandlung zwischen Zahlensystemen]]