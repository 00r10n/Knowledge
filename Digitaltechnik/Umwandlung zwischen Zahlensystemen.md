# Umwandlungen
## Potenzsumme von Basis $B$ zu dezimal
Stellen werden von rechts nach links, bei 0 beginnend durchnummeriert.
Jede Stelle hat die Wertigkeit $B^i$. 
Jede Stelle mit ihrem Stellenwert multiplizieren und davon die Summe bilden.
$$
\sum a_i*B^i
$$
Nachteil:
	Bei großen Basen und vielen Stellen sind viele Potenzen zu berechnen
## Horner Schema 1: Basis $B$ zu dezimal
am Beispiel $10011001_2$ 
$$
10011001_2=((((((\underline 1*2+\underline 0)*2+\underline 0)*2+\underline 1)*2+\underline 1)*2+\underline 0)*2+\underline 0)*2+\underline 1
$$
Vorteil:
	Nur Multiplikation nötig
### Vorgehen:
- Beginnen mit der höchstwertigen Ziffer.
- Das bisherige Ergebnis mit $B$ multiplizieren
- Die nächste Ziffer addieren
- wiederholen bis alle Ziffern verrechnet sind
## Horner Schema 2: dezimal zu Basis $B$
- Die Eingangszahl wird ganzzahlig durch $B$ dividiert.
- Bis 0 erreicht wird.
- Die dabei entstehenden Reste sind die Ziffern, beginnend mit der kleinsten (von rechts nach links)
## Basis $B_1$ zu Basis $B_2$
Immer möglich ist es, die Eingangszahl mittel Horner Schema 1 oder Potenzsumme in eine Dezimalzahl um zu wandeln und sie anschließend mittels Horner Schema 2 zur Basis $B_2$ um zu formen.
# Hexadezimal, Oktal und Binär durch gruppieren.
Von Hexadezimal und Oktal zu Binär und von Binär zu Oktal bzw Hexadezimal kann umgerechnet werden, indem Gruppen gebildet werden.
- Eine hexadezimal Stelle entspricht 4 binär Stellen
- Eine oktale Stelle entspricht 3 binär Stellen
Wandelt man nun "Blockweise" um, erhält man die entsprechende\*n Stellen im entsprechend anderen Zahlensystem
Eventuell muss mit führenden Nullen aufgefüllt werden
