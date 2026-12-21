---
title: Transformation von Funktionsgraphen Übungen
tags:
  - Oberstufe
  - Analysis
  - Aufgaben
draft: true
created: 2026-12-21
aliases:
  - Transformation von Funktionsgraphen Übungen
  - Aufgaben zu Transformation von Funktionsgraphen
---

%%
Vorlage: Übungsaufgaben.
Herkunft: Eigene Aufgaben zur Nachhilfestunde aus Extra/Eingang/2026-12-21-469c4141, Lösungen selbst gerechnet. Keine fremden Quellen.
Bewusst NICHT übernommen: nichts.
%%

Die Regeln stehen in [[Transformation von Funktionsgraphen]]. Hier geht es ums Üben.

Rechne die Aufgaben erst selbst, bevor du die Lösung aufklappst.

## Teil 1: Transformationen erkennen

> [!note] Aufgabe 1
> Es ist $f(x) = \sqrt{x}$. Beschreibe, wie der Graph der neuen Funktion aus dem Graphen von $f$ entsteht.
>
> a) $g(x) = \sqrt{x} + 3$
> b) $g(x) = \sqrt{x + 2}$
> c) $g(x) = -\sqrt{x}$
> d) $g(x) = 0{,}5 \cdot \sqrt{x}$
>
>> [!tip]- Tipp, falls du hängst
>> Steht die Änderung innerhalb oder außerhalb der Wurzel? Innen wirkt auf x, außen auf y.
>
>> [!success]- Lösung anzeigen
>> **a)** $g(x) = f(x) + 3$: um 3 nach oben verschoben.
>>
>> **b)** $g(x) = f(x + 2) = f(x - (-2))$: um 2 nach **links** verschoben.
>>
>> **c)** $g(x) = -f(x)$: an der x-Achse gespiegelt.
>>
>> **d)** $g(x) = 0{,}5 \cdot f(x)$: in y-Richtung mit dem Faktor $0{,}5$ gestaucht.

> [!note] Aufgabe 2
> Es ist $f(x) = x^2$. Gib den Funktionsterm der neuen Funktion $g$ an.
>
> a) Der Graph wird um 4 nach rechts verschoben.
> b) Der Graph wird um 2 nach unten verschoben.
> c) Der Graph wird in y-Richtung mit dem Faktor 3 gestreckt und an der x-Achse gespiegelt.
>
>> [!success]- Lösung anzeigen
>> **a)** $$
>> g(x) = f(x - 4) = \boxed{(x - 4)^2}
>> $$
>>
>> **b)** $$
>> g(x) = f(x) - 2 = \boxed{x^2 - 2}
>> $$
>>
>> **c)** $$
>> g(x) = -3 \cdot f(x) = \boxed{-3x^2}
>> $$

## Teil 2: Mit Wertetabellen arbeiten

> [!note] Aufgabe 3
> Es ist $f(x) = \sqrt{x}$ und $g(x) = f(x + 1) - 2 = \sqrt{x + 1} - 2$.
>
> a) Berechne $g(-1)$, $g(0)$, $g(3)$ und $g(8)$.
> b) Beschreibe, wie der Graph von $g$ aus dem Graphen von $f$ entsteht. Wo liegt der Startpunkt?
>
>> [!success]- Lösung anzeigen
>> **a)** $$
>> \begin{aligned}
>> g(-1) &= \sqrt{0} - 2 = \boxed{-2} \\
>> g(0) &= \sqrt{1} - 2 = \boxed{-1} \\
>> g(3) &= \sqrt{4} - 2 = \boxed{0} \\
>> g(8) &= \sqrt{9} - 2 = \boxed{1}
>> \end{aligned}
>> $$
>>
>> **b)** Um 1 nach links und um 2 nach unten verschoben. Der Startpunkt $(0 \mid 0)$ wandert nach
>> $(-1 \mid -2)$, das passt zu $g(-1) = -2$.

> [!note] Aufgabe 4
> Es ist $f(x) = \sqrt{x}$ und $k(x) = f\left(\frac{1}{3}x\right) = \sqrt{\frac{x}{3}}$.
>
> a) Berechne $k(3)$, $k(12)$ und $k(27)$.
> b) Bei welchem $x$ hat $k$ denselben Funktionswert wie $f$ bei $x = 4$?
> c) Mit welchem Faktor wird der Graph in x-Richtung gestreckt?
>
>> [!tip]- Tipp, falls du hängst
>> Damit derselbe Wert herauskommt, muss in der Klammer dieselbe Zahl stehen wie vorher.
>
>> [!success]- Lösung anzeigen
>> **a)** $$
>> k(3) = \sqrt{1} = \boxed{1}, \qquad k(12) = \sqrt{4} = \boxed{2}, \qquad k(27) = \sqrt{9} = \boxed{3}
>> $$
>>
>> **b)** $f(4) = 2$. In der Klammer muss $4$ stehen: $\frac{1}{3}x = 4$, also $\boxed{x = 12}$.
>> Probe: $k(12) = 2$, siehe a).
>>
>> **c)** Jeder Punkt liegt dreimal so weit von der y-Achse entfernt: Streckung mit dem Faktor $\boxed{3}$.

## Teil 3: Kombinieren und begründen

> [!note] Aufgabe 5
> Der Graph von $f(x) = \sqrt{x}$ wird zuerst um 2 nach rechts verschoben, dann in y-Richtung mit dem
> Faktor 3 gestreckt und zuletzt um 1 nach unten verschoben.
>
> a) Gib den Funktionsterm von $g$ an.
> b) Gib den Startpunkt des Graphen von $g$ an und berechne $g(6)$.
>
>> [!success]- Lösung anzeigen
>> **a)** $$
>> \sqrt{x} \;\rightarrow\; \sqrt{x - 2} \;\rightarrow\; 3\sqrt{x - 2} \;\rightarrow\; \boxed{g(x) = 3\sqrt{x - 2} - 1}
>> $$
>>
>> **b)** Der Startpunkt $(0 \mid 0)$ wandert nach rechts zu $(2 \mid 0)$, bleibt beim Strecken liegen
>> (y-Wert 0) und wandert dann nach unten zu $\boxed{(2 \mid -1)}$.
>> $$
>> g(6) = 3\sqrt{6 - 2} - 1 = 3 \cdot 2 - 1 = \boxed{5}
>> $$

> [!note] Aufgabe 6
> Es ist $f(x) = x^2$. Zeige, dass eine Stauchung in x-Richtung mit dem Faktor $\frac{1}{2}$ hier denselben
> Graphen liefert wie eine Streckung in y-Richtung mit dem Faktor 4.
>
>> [!success]- Lösung anzeigen
>> Stauchung in x-Richtung mit $\frac{1}{2}$ heißt $f(2x)$:
>> $$
>> f(2x) = (2x)^2 = 4x^2 = 4 \cdot f(x)
>> $$
>> Das ist genau die Streckung in y-Richtung mit dem Faktor 4. Bei Parabeln reicht deshalb ein Faktor
>> $a$ vor der Klammer, siehe [[Scheitelform]].

> [!note] Aufgabe 7
> Der Graph von $f(x) = \sqrt{x}$ wird um 1 nach rechts verschoben und in x-Richtung mit dem Faktor 2
> gestreckt.
>
> a) Gib den Funktionsterm an, wenn **zuerst verschoben** und dann gestreckt wird.
> b) Gib den Funktionsterm an, wenn **zuerst gestreckt** und dann verschoben wird.
> c) Vergleiche die Startpunkte. Spielt die Reihenfolge eine Rolle?
>
>> [!tip]- Tipp, falls du hängst
>> Bei jedem Schritt ersetzt du im **aktuellen** Term jedes $x$: beim Verschieben nach rechts durch
>> $x - 1$, beim Strecken in x-Richtung mit Faktor 2 durch $\frac{x}{2}$.
>
>> [!success]- Lösung anzeigen
>> **a)** $$
>> \sqrt{x} \;\rightarrow\; \sqrt{x - 1} \;\rightarrow\; \boxed{\sqrt{\tfrac{x}{2} - 1}}
>> $$
>>
>> **b)** $$
>> \sqrt{x} \;\rightarrow\; \sqrt{\tfrac{x}{2}} \;\rightarrow\; \boxed{\sqrt{\tfrac{x - 1}{2}}}
>> $$
>>
>> **c)** Bei a) wird die Wurzel null für $\frac{x}{2} - 1 = 0$, also Startpunkt $(2 \mid 0)$: Der
>> verschobene Startpunkt $(1 \mid 0)$ wird beim Strecken mit nach außen gezogen. Bei b) wird sie null
>> für $x - 1 = 0$, also Startpunkt $(1 \mid 0)$. Die Reihenfolge spielt also eine Rolle, wenn
>> Verschiebung und Streckung in **derselben** Richtung passieren.
