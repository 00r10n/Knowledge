Die Integralrechnung findet immer dann Anwendung, wenn die [[Fläche]] unter einem [[Funktion]]sgraphen bestimmt werden soll.
# Berechnung von Integralen
## Allgemeines Vorgehen bei einem Intervall ohne Schnittpunkte mit der X-Achse:
Das Integral einer Funktion über ein Intervall a->b wird geschrieben als:
$$
\int_a^b f(x) dx
$$
um dies zu berechnen, muss erst die [[Stammfunktion]] $F(x)$ für $f(x)$ bestimmt werden.
$$
_a^b[F(x)]
$$
Daraus ergibt sich dann folgende Rechnung:
$$
|F(a)-F(b)|
$$
## Vorgehen bei Intervallen, die Schnittpunkte mit der X- Achse enthalten:
Betrachten wir als Beispiel das Integral
$$
\int_{-2}^4 4x^3 dx
$$
Zunächst müssen alle im Intervall liegende [[Schnittpunkte]] gefunden werden.
Das ist in diesem Fall nur $x_1=0$.
Um nun den [[Flächeninhalt]] des Funktionsgraphen zu bestimmen addieren wir die Beträge der Integrale links und rechts des Schnittpunktes.
$$
|\int_{-2}^0 4x^3dx|+|\int_0^4 4x^3dx|
$$
$$
\begin{align}
|_{-2}^0[x⁴]|+|_0^4[x^4]|\\
=|(0-16)|+|(256-0)|\\
= 272
\end{align}
$$
Dieses Vorgehen lässt sich auf eine beliebige Zahl von [[Nullstellen]] anwenden. Es werden entsprechende "Unterintervalle" gebildet und die Beträge der entsprechenden Integrale addiert.



# Grafische Herleitung:
Gegeben ist eine lineare Gleichung.
Zum Beispiel $$f(x)=0.5x$$
![[Pasted image 20251122092836.png]]
Wenn diese Funktion die Geschwindigkeit über der Zeit darstellt, dann ist der [[Flächen]]inhalt unter der Geraden die zurückgelegte Strecke.

Wollen wir also die, seit Messungsbeginn ($x=0$) zurückgelegte Strecke berechnen, ist der Flächeninhalt bis zum Zielzeitpunkt (z.B. $x=4$) ein Dreieck, dessen Flächeninhalt sich mit folgender Formel berechnen lässt.$$A=\frac{a\times b}{2}$$
In diesem Fall ist die zurückgelegte Strecke also:
$$
A=\frac{x\times y}{2}
$$
$$A=\frac{4\times 2}{2}=4$$
Um eine allgemeine Formel für den Flächeninhalt unter der Geraden zu erhalten, setzen wir für $y$ die Funktion der Geraden ein, sodass wir folgende Stammfunktion erhalten:
$$
\begin{align*}
A=&\frac{x\times y}{2}|y=f(x)=0.5x\\
A=&\frac{x\times 0.5x}{2}\\
A=&\frac{0.5}{2}\times x²\\
A=&0.25\times x²
\end{align*}
$$
![[Pasted image 20251122094151.png]]
