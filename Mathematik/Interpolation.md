Die Interpolation wird gebraucht um *Zwischenwerte* aus Tabellenwerken zu errechnen und stellt im Prinzip einen angewandten [[Strahlensatz]] dar
# lineare Interpolation
## Ausgangssituation
### Beispiel aus Tafel 3:
Die Tabelle gibt das Alkoholvolumen bei 20°C in Litern in 1000 Litern AWM an.

| %vol | 26,8°C |
| ---- | ------ |
| 52,0 | 517,2  |
| 53,0 | 527,1  |
Die Tabelle ist in 1%Vol schritten skaliert. Wollen wir nun den Wert für 52,4%Vol bei 26,8°C ablesen, müssen wir interpolieren.

| %vol     | 26,8°C |
| -------- | ------ |
| **52,0** | 517,2  |
| **52,4** | x      |
| **53,0** | 527,1  |
## Berechnung
**Der Wert für x lässt sich wie folgt berechnen:**
$$
\begin{align*}
x=&517,2+(527,1-517,2)*\frac{52,4-52} {53,0-52,0}\\\\
x=&517,2+9,9*\frac{0,4} {1}\\\\
x=&517,2+9,9*0,4 = \underline{\underline{521,16}}
\end{align*}
$$
In Worten:
Ausgangspunkt rechts + Gesamtweg rechts `*` (Teilweg links / Gesamtweg links)

### Allgemeine Formel:
|             | Reihe A | Reihe B |
| ----------- | ------- | ------- |
| **Reihe c** | cA      | cB      |
| **Reihe z** | zA      | x       |
| **Reihe d** | dA      | dB      |
$$
x = dB + (cB-dB)*\frac{zA-dA} {cA-dA}
$$
# Bilineare Interpolation
Liegt der gesuchte Wert nicht nur zwischen zwei Spalten **oder** zwei Zeilen,
sondern sowohl zwischen zwei Spalten **als auch** zwischen zwei Zeilen,
muss Bilinear interpoliert werden.
## Beispiel aus Tafel 3:
### Ausgangssituation:
Die Tabelle gibt das Alkoholvolumen bei 20°C in Litern in 1000 Litern AWM an.

| %Vol     | 26,8°C | 27,0°C |
| -------- | ------ | ------ |
| **52,0** | 517,2  | 517,1  |
| **53,0** | 527,1  | 527,0  |
Wollen wir hier den Wert für 52,4%Vol bei 26,9°C erhalten müssen wir Bilinear interpolieren.

| %Vol     | 26,8°C | 26,9°C | 27,0°C |
| -------- | ------ | ------ | ------ |
| **52,0** | 517,2  |        | 517,1  |
| **52,4** |        | x      |        |
| **53,0** | 527,1  |        | 527,0  |
Um hier Interpolieren zu können, müssen wir zunächst die Werte für (52,0%Vol bei 26,9°C) und (53,0%Vol bei 26,9°C) Interpolieren.

| %Vol     | 26,8°C | 26,9°C | 27,0°C |
| -------- | ------ | ------ | ------ |
| **52,0** | 517,2  | a      | 517,1  |
| **52,4** |        | x      |        |
| **53,0** | 527,1  | b      | 527,0  |
### Berechnung von a:
$$
\begin{align*}
a=&517,1+(517,2-517,1)*\frac{26,9-27} {26,8-27}\\\\
a=&517,1+0,1*\frac{-0,1} {-0,2}\\\\
a=&517,1+0,1* 0,5 = \underline{\underline{517,15}}
\end{align*}
$$
### Berechnung von b:
$$
\begin{align*}
b&=527,0+(527,1-527,0)*\frac{26,9-27} {26,8-27}\\\\
b&=527,0+0,1*0,5=\underline{\underline{527,05}}\\\\
b&=527,0+0,1*0,5=\underline{\underline{527,05}}
\end{align*}
$$
### Berechnung von c:
Jetzt wo die Werte für a und b bekannt sind kann *ganz normal* interpoliert werden.

| %Vol     | 26,8°C | 26,9°C | 27,0°C |
| -------- | ------ | ------ | ------ |
| **52,0** | 517,2  | 517,15 | 517,1  |
| **52,4** |        | x      |        |
| **53,0** | 527,1  | 527,05 | 527,0  |
$$
\begin{align*}
x=&517,15+(527,05-517,15)*\frac{52,4-52,0}{53,0-52,0}\\\\
x=&517,15 + 9,9*\frac{0,4}1\\\\
x=&517,15+9,9*0,4=\underline{\underline{521,11}}
\end{align*}
$$
## Allgemeine Formel:

|             | Reihe A | Reihe B | Reihe C | Reihe D |
| ----------- | ------- | ------- | ------- | ------- |
| **Reihe e** | eA      | eB      | eC      | eD      |
| **Reihe f** | fA      | fB      | xf      | fD      |
| **Reihe g** | gA      |         | x       |         |
| **Reihe h** | hA      | hB      | xh      | hD      |
$$
\begin{align*}
xf=fD+(fB-fD)*\frac{eC-eD}{dB-eD}\\\\
xh=hD+(hB-hD)*\frac{eC-eD}{dB-eD}\\\\
x=xf+(xh-xf)*\frac{gA-fA}{hA-fA}
\end{align*}
$$
### Alles in einer Formel:
$$
x=(fD+(fB-fD)*\frac{eC-eD}{dB-eD})+((hD+(hB-hD)*\frac{eC-eD}{dB-eD})(fD+(fB-fD)*\frac{eC-eD}{dB-eD}))*\frac{gA-fA}{hA-fA}$$
