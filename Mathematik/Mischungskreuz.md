Das Mischungskreuz ist eine Anwendung der Mischungsformel, um das Mischungsverhältnis zweier Mischungskomponenten mit bekannten Konzentrationen zu errechnen, so dass die Mischung eine gewünschte (dazwischen liegende) Zielkonzentration erhält.
# Anwendung
![[Unbenannt 1.png]]
- z-y gibt die Mengenteile für Zutat 1 an
- x-y gibt die Mengenteile für Zutat 2 an
- $x-y=(z-y)+(x-z)$ gibt die *Gesamtmengenteile* an
- ist die Menge einer der beiden Zutaten bekannt, lässt sich über den Dreisatz die Menge der zweiten Zutat berechnen.
- Soll im Austausch gearbeitet werden, so entspricht die angegebene Menge der *ausgangs AWM* der Summe der Mengenteile von Zutat 1 und 2 (=x-y), sodass die Mengen der einzelnen Zutaten wieder über den Dreisatz ermittelt werden können.
# Herleitung aus der [[Mischungsformel]]
## Die [[Mischungsformel]]:
$$
Konz\: Mischung = \frac{Menge1*Konz1+Menge2*Konz2+...+Menge_n*Konz_n} {Menge1+Menge2+...+Menge_n}
$$
## Herleitung
$$
\begin{align}
c_M=\frac{V_1*c_1+V_2*c_2}{V_1+V_2}& \qquad \vert{*(V_1+V_2)}\\
c_M*(V_1+V_2)=V_1*c_1+V_2*c_2 \\
c_M*V_1+c_M*V_2=V_1*c_1+V_2*c_2 & \qquad \vert{-(V_2*c_2)} \\
c_M*V_1+c_M*V_2-c_2*V_2=V_1*c_1\\
c_M*V_1+(c_M-c_2)*V_2=V_1*c_1 & \qquad \vert{-(V_1*c_M)}\\
V_2*(c_M-c_2)=V_1*c_1-V_1*c_M\\
V_2*(c_M-c_2)=V_1*(c_1-c_M) & \qquad \vert{\div(c_1-c_M)}\\
V_2*\frac{c_M-c_2}{c_1-c_M}=V_1
\end{align}
$$ 