---
aliases:
  - LGS
---
# Allgemeines
Lineare Gleichungssysteme sind 2 oder mehr [[Gleichung]]en, mit [[Variablen]].
## Die allgemeine form eines LGS
$$
\begin{align}
a_{11}x_1 + a_{12}x_2&=b_1\\
a_{21}x_1 + a_{22}x_2&=b_2
\end{align}
$$
# Wege zum Lösen von LGS
## Gleichsetzen
Beide Gleichungen werden nach der selben Variablen umgeformt und können einander dann gleich gesetzt werden. Daber entfällt dann eine der Variablen, die Andere kann durch [[Äquivalenzumformung]]en gefunden werden. Durch Einsetzen der gefundenen Variablen in eine der original- [Gleichungen](Gleichung), lässt sich dann auch die zunächst weggefallene Variable bestimmen
## Einsetzverfahren
Eine der Gleichungen wird nach einer der enthaltenen Variablen umgeformt. Der dadurch erhaltene [[Term]] wird in der anderen Gleichung eingesetzt. Dadurch lässt sich Variable1 durch Variable2 ausdrücken und die erhaltene Gleichung kann gelöst werden. Danach wird wie beim Gleichsetzen der erhaltene Wert eingesetzt und die zweite Gleichung gelöst.
## Additions/ Eliminationsverfahren
Beide Gleichungen werden so multipliziert / erweitert, dass durch addition der beiden eine der Variablen weg fällt. Die so erhaltene Gleichung hat nur noch eine Variable und kann gelöst werden. Die zweite Variable wird durch einsetzen des erhaltenen Wertes in die original Gleichungen gefunden.
## Behandeln von Parametern:
Parameter verändern das vorgehen nicht großartig, sie werden behandelt wie normale zahlen, lediglich eine Fallbetrachtung z.B. bei Division oder Multiplikation mit Null ist von Nöten
# Gaußsches Eliminationsverfahren:
## Ausgangspunkt:
ein LGS mit n Variablen und >= n Gleichungen kann mithilfe des Gaußschen Eliminationsverfahren gelöst werden.
## Vorgehen am Beispiel von 3 Gleichungen
$$
\begin{align}
x+y+z = 6 \:&| \:I\\
2x - y - 3z = 9 \:&| \:II\\
3x+2y-z=4\:&|\:III
\end{align}
$$
zunächst wird in Gleichung $II$ und $III$ das $x$ eliminiert. Dafür rechnen wir:
$$II+(-2I)$$
und
$$III+(-3I)$$
Damit erhalten wir:
$$
\begin{align}
x+y+z = 6 \:&| \:I\\
2x - y - 3z = 9 \:&| \:II\\
3x+2y-z=4\:&|\:III\\
-3y+z = -3\:&|\:IV=(II-2I)\\
-y-4z=-14\:&|\:V = (III-3I)
\end{align}
$$
Nun werden die Erhaltenen Funktionen $IV$ und $V$ nach bekannter Methodik miteinander verrechnet
$$
\begin{align}
x+y+z = 6 \:&| \:I\\
2x - y - 3z = 9 \:&| \:II\\
3x+2y-z=4\:&|\:III\\
-3y+z = -3\:&|\:IV=(II-2I)\\
-y-4z=-14\:&|\:V = (III-3I)\\
-13y=-26\:&|\:VI = (4IV+V)
\end{align}
$$
Durch umformen von $VI$ erhalten wir $y=2$
Das setzen wir in $IV$ ein:
$$
\begin{align}
-3*2+z=-3 \:&|+6\\
z=3\:&
\end{align}
$$
Und dann in $I$:
$$
\begin{align}
x+y+z=6\:&\\
x+2+3=6\:&|\:-5\\
x=1\:&
\end{align}
$$
so erhalten wir die lösung:
$$
\begin{align}
x=&1\\
y=&3\\
z=&2
\end{align}
$$
