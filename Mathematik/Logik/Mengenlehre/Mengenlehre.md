---
tags:
  - DHBW_Logik_1
---
Unter einer Menge verstehen wir jede Zusammenfassung $M$ von bestimmten wohlunterschiedenen Objekten $m$ unserer Anschauung oder useres Denkens zu einem Ganzen - Georg Cantor
# Definitionen von Relevanten Begriffen der Mengenlehre
## Menge
Eine Menge ist eine Sammlung von Objekten, betrachtet als Einheit
## Element
Ein Element ist ein beliebiges Objekt, das in einer Menge enthalten ist.
## Mächtigkeit
Die Mächtigkeit $|M|$ einer Menge $M$ ist die Anzahl der in ihr enthaltenen Elemente
## Teilmenge
Eine Menge $M_1$ heißt Teilmenge von $M_2$ ($M_1\subseteq M_2$), wenn für alle $x\in M_1$ auch $x\in M_2$ gilt.
## Echte Teilmenge
Erweiterung der Definition von Teilmengen, im Gegensatz zur Teilmenge darf die Echte Teilmenge nicht gleich der Obermenge sein.
$M_1\subset M_2$ oder je nach [[Konvention]] $M_1\subsetneq M_2$

## Mengengleichheit
Zwei Mengen sind einander gleich ($M_1=M_2$), wenn für alle Elemente $x$ gilt:
$x\in M_1$ [[gdw]]. $x\in M_2$, d.h. wenn $M_1$ und $M_2$ die selben Elemente enthalten.
## Trägermenge T
auch Universum genannt, ist die Gesamtmenge aller möglichen Elemente
# Darstellung von Mengen
- Als Explizite Aufzählung:
	- $A=\{1,2,3,4,7\}$
	- $\mathbb{N} = \{0,1,2,3,...\}$ -- Achtung in der [[Informatik]] gehört die Null zu den Natürlichen Zahlen
- Beschreibung (Deskriptive Form)
	- $A=\{n\in \mathbb{N} | n\:ist\:Primzahl\:und\:n<=13\}$
	- $B=\{3*n|n\in \mathbb{N}\}$
- Mengenzugehörigkeit
	- $2\in A$ (2 ist in A, 2 ist Element von A)
	- $4\notin A$ (4 ist nicht in A, 4 ist kein Element von A)
# Eigenschaften von Mengen
- Mengen sind ungeordnet
- Jedes Element kommt nur ein mal vor
# Einige wichtige Mengen
| Zeichen              | Darstellung                                                 |                                                             |
| -------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| $\emptyset$          | {}                                                          | die Leere Menge                                             |
| $\mathbb{N}$         | {0,1,2,3,...}                                               | Die Natürlichen Zahlen (Informatik zählt 0 zu $\mathbb{N}$) |
| $\mathbb{N}^{\geq1}$ | {1,2,3,...}                                                 | Die positiven Natürlichen Zahlen                            |
| $\mathbb{Z}$         | {...,-2.-1,0,1,2,...}                                       | Die ganzen Zahlen                                           |
| $\mathbb{Q}$         | $\{\frac pq \|p\in \mathbb{Z}, q \in \mathbb{N}^{\geq 1}\}$ | Die rationalen Zahlen                                       |
| $\mathbb{R}$         | alle Zahlen auf der Zahlengerade                            | die reellen Zahlen                                          |
| $\mathbb{B}$         | {0,1}                                                       | Die Bool'sche Menge                                         |
# Mengenoperationen:
| Name        | Zeichen                     | Logischer Name |
| ----------- | --------------------------- | -------------- |
| Vereinigung | $A\cup B$                   | ODER           |
| Schnitt     | $A\cap B$                   | UND            |
| Differenz   | $A\setminus B$              |                |
| Komplement  | $\neg A$ oder $\overline A$ | NICHT          |
# Rechenregeln
## Kommutativgesetze
- $M\cup P = P \cup M$
- $M\cap P = P \cap M$
## Assoziativgesetze
- $M\cup (P\cup S) = (M\cup P)\cup S$
- $M\cap (P\cap S) = (M\cap P)\cap S$
## Distributivgesetze
- $M\cup (P\cap S) = (M\cup P)\cap(M\cup S)$
- $M\cap (P\cup S) = (M\cap P)\cup(M\cap S)$
## Gesetze von De Morgan
- $\overline{M\cup P} = \overline M \cap \overline P$
- $\overline{M\cap P} = \overline M \cup \overline P$
## Neutrale Elemente
- $M\cup \emptyset = M$
- $M\cap T = M$
## Inverse Elemente
- $M\cup\overline M = T$
- $M\cap \overline M = \emptyset$
## Absorbierende Elemente
- $M\cup T = T$
- $M\cap \emptyset = \emptyset$
## Idempotenz
- $M\cup M = M$
- $M\cap M = M$
## Doppeltes Komplement
- $\overline{\overline{M}} = M$
