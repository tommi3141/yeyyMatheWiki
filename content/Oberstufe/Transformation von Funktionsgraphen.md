---
tags:
  - Oberstufe
  - Analysis
  - Erklärung
draft: true
created: 2026-12-21
aliases:
  - Transformationen von Funktionsgraphen
  - Funktionsgraphen verschieben
  - Funktionsgraphen strecken
  - Verschieben, Strecken und Spiegeln
---

%%
Vorlage: Erklär-Notiz Oberstufe.
Herkunft: Tafelfotos und Sprachnachricht aus Extra/Eingang/2026-12-21-469c4141 (eigene Nachhilfestunde, eigene Inhalte, keine übernommenen Quellen).
%%

Wenn du einen Funktionsgraphen kennst, kennst du eigentlich schon ganz viele. Mit ein paar kleinen
Änderungen am Funktionsterm kannst du ihn nach oben, unten, rechts oder links schieben, ihn strecken,
stauchen oder spiegeln. Im Abitur brauchst du das ständig, z. B. wenn du aus einem Graphen den
Funktionsterm aufstellen sollst.

Als Beispiel nehmen wir die ganze Zeit die Wurzelfunktion $f(x) = \sqrt{x}$.

> [!info]+ Definition
> Aus einer Funktion $f$ entstehen durch Transformation neue Funktionen:
>
> | Neuer Term | Was mit dem Graphen passiert |
> |---|---|
> | $f(x) + e$ | Verschiebung um $e$ **nach oben** ($e < 0$: nach unten) |
> | $f(x - d)$ | Verschiebung um $d$ **nach rechts** ($d < 0$: nach links) |
> | $a \cdot f(x)$ | Streckung in **y-Richtung** mit Faktor $a$ |
> | $f(b \cdot x)$ | Streckung in **x-Richtung** mit Faktor $\frac{1}{b}$ |
>
> Sonderfälle: $-f(x)$ spiegelt an der **x-Achse**, $f(-x)$ spiegelt an der **y-Achse**.

**Faustregel:** Was **außerhalb** der Klammer passiert, wirkt auf die y-Werte und macht genau das, was
dasteht. Was **innerhalb** der Klammer passiert, wirkt auf die x-Werte und macht das Gegenteil.

## Idee und Herleitung

Am besten versteht man das mit einer Wertetabelle. Schau dir an, welche Werte bei den neuen Funktionen
herauskommen:

| $x$ | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| $f(x) = \sqrt{x}$ | 0 | 1 | 1,41 | 1,73 | 2 | 2,24 |
| $h(x) = \sqrt{x} + 1$ | 1 | 2 | 2,41 | 2,73 | 3 | 3,24 |
| $g(x) = \sqrt{x - 1}$ | – | 0 | 1 | 1,41 | 1,73 | 2 |
| $i(x) = 2 \cdot \sqrt{x}$ | 0 | 2 | 2,83 | 3,46 | 4 | 4,47 |

(Die Werte sind auf zwei Nachkommastellen gerundet. Bei $g(0)$ steht ein Strich, weil $\sqrt{-1}$ nicht
definiert ist.)

### Verschieben nach oben oder unten

$$
h(x) = f(x) + 1 = \sqrt{x} + 1
$$

In der Tabelle ist jeder Wert von $h$ genau um 1 größer als der von $f$. Jeder Punkt des Graphen wandert
also um 1 nach oben. Mit $f(x) - 2 = \sqrt{x} - 2$ wandert er um 2 nach unten.

### Verschieben nach rechts oder links

$$
g(x) = f(x - 1) = \sqrt{x - 1}
$$

Bei $f$ kommt an der Stelle $x = 0$ der Wert $0$ heraus. Damit bei $g$ in der Wurzel eine $0$ steht,
musst du jetzt $x = 1$ einsetzen, denn $1 - 1 = 0$. Genauso bekommst du $f(1) = 1$ erst bei $g(2)$.
In der Tabelle rutscht die Zeile von $f$ also um eine Spalte nach rechts: Der Graph ist um 1 **nach
rechts** verschoben, obwohl ein **Minus** dasteht.

Mit $f(x - 3)$ geht es um 3 nach rechts, mit $f(x + 2)$ um 2 nach links.

### Strecken und Stauchen in y-Richtung

$$
i(x) = 2 \cdot f(x) = 2\sqrt{x}
$$

Jeder y-Wert wird verdoppelt, der Graph wird also in y-Richtung mit dem Faktor 2 gestreckt. Allgemein
bei $a \cdot f(x)$:

- $\lvert a \rvert > 1$: Streckung (der Graph wird „steiler“)
- $\lvert a \rvert < 1$: Stauchung (der Graph wird „flacher“)
- $a < 0$: zusätzlich Spiegelung an der x-Achse, z. B. $-3 \cdot f(4) = -3 \cdot \sqrt{4} = -6$

Punkte auf der x-Achse bleiben dabei liegen, denn $a \cdot 0 = 0$.

### Strecken und Stauchen in x-Richtung

$$
j(x) = f\left(\tfrac{1}{2}x\right) = \sqrt{\tfrac{x}{2}}
$$

Wir wissen $f(3) = \sqrt{3} \approx 1{,}73$. Welches $x$ musst du bei $j$ einsetzen, damit derselbe Wert
herauskommt? In der Klammer muss wieder $3$ stehen, also $\frac{1}{2}x = 3$ und damit $x = 6$:

$$
j(6) = f\left(\tfrac{1}{2} \cdot 6\right) = f(3) \approx 1{,}73
$$

Genauso ist $j(2) = f(1) = 1$, $j(4) = f(2) \approx 1{,}41$ und $j(8) = f(4) = 2$. Jeder Punkt liegt
jetzt doppelt so weit von der y-Achse entfernt: Der Graph ist in x-Richtung mit dem Faktor **2** gestreckt,
obwohl in der Klammer $\frac{1}{2}$ steht.

Allgemein streckt $f(b \cdot x)$ den Graphen in x-Richtung mit dem Faktor $\frac{1}{b}$. Für $b > 1$ wird
er also gestaucht, für $0 < b < 1$ gestreckt.

### Spiegeln

- $-f(x)$: Alle y-Werte wechseln das Vorzeichen, Spiegelung an der **x-Achse**.
- $f(-x)$: Der Wert, den $f$ bei $x = 4$ hatte, kommt jetzt bei $x = -4$ heraus. Spiegelung an der
  **y-Achse**. Für $f(x) = \sqrt{x}$ heißt das: $\sqrt{-x}$ ist nur für $x \le 0$ definiert, der
  Graph liegt jetzt links.

> [!tip]- Kennst du schon von Parabeln
> In der [[Scheitelform]] $a(x - d)^2 + e$ steckt genau das: $a$ streckt in y-Richtung, $d$ verschiebt
> nach rechts, $e$ nach oben. Bei der Sinusfunktion in [[Funktionsterm aufstellen]] kommt noch der
> Faktor $b$ für die x-Richtung dazu.

## Vorgehen

So liest du aus einem Term ab, was mit dem Graphen von $f$ passiert:

1. **Innen** (in der Klammer) nachsehen: Steht dort $x - d$, wird um $d$ nach rechts verschoben. Steht dort
   ein Faktor $b \cdot x$, wird in x-Richtung mit $\frac{1}{b}$ gestreckt. Steht dort $-x$, wird an der
   y-Achse gespiegelt.
2. **Außen** nachsehen: Ein Faktor $a$ vor $f$ streckt in y-Richtung mit $a$ (bei $a < 0$ mit Spiegelung
   an der x-Achse).
3. Ein Summand $+e$ hinten verschiebt um $e$ nach oben.
4. Zur Kontrolle einen markanten Punkt verfolgen, z. B. den Startpunkt $(0 \mid 0)$ der Wurzelfunktion.

## Beispiel

> [!example]+ Beispiel
> Beschreibe, wie der Graph von $g(x) = -\frac{1}{2}x^3$ aus dem Graphen von $f(x) = x^3$ entsteht, und
> berechne $g(2)$.
>
>> [!success]- Lösung anzeigen
>> Es ist $g(x) = -\frac{1}{2} \cdot f(x)$. Der Faktor steht außen, wirkt also auf die y-Werte:
>> Stauchung in y-Richtung mit dem Faktor $\frac{1}{2}$ und Spiegelung an der x-Achse.
>> $$
>> g(2) = -\tfrac{1}{2} \cdot f(2) = -\tfrac{1}{2} \cdot 2^3 = -\tfrac{1}{2} \cdot 8 = \boxed{-4}
>> $$

> [!example]+ Beispiel
> Der Graph von $f(x) = \sqrt{x}$ wird um 3 nach rechts und um 2 nach unten verschoben. Gib den neuen
> Funktionsterm und den neuen Startpunkt an.
>
>> [!success]- Lösung anzeigen
>> Nach rechts heißt: in der Klammer $x - 3$. Nach unten heißt: außen $-2$.
>> $$
>> g(x) = f(x - 3) - 2 = \boxed{\sqrt{x - 3} - 2}
>> $$
>> Der Startpunkt $(0 \mid 0)$ wandert nach $(3 \mid -2)$. Probe: $g(3) = \sqrt{0} - 2 = -2$.

## Typische Fehler

> [!failure]- Häufiger Fehler: Minus heißt nach links
> $$
> f(x - 1) \quad\Rightarrow\quad \text{um 1 nach links}
> $$
> Das stimmt nicht, weil $f(x-1)$ den alten Wert $f(0)$ erst bei $x = 1$ liefert, also weiter rechts.
>
>> [!success] So stimmt es
>> $$
>> f(x - 1) \quad\Rightarrow\quad \text{um 1 nach rechts}, \qquad f(x + 1) \quad\Rightarrow\quad \text{um 1 nach links}
>> $$

> [!failure]- Häufiger Fehler: Faktor in der Klammer
> $$
> f\left(\tfrac{1}{2}x\right) \quad\Rightarrow\quad \text{in x-Richtung mit Faktor } \tfrac{1}{2} \text{ gestaucht}
> $$
> Das stimmt nicht, weil du für denselben Funktionswert jetzt ein doppelt so großes $x$ einsetzen musst
> ($j(6) = f(3)$).
>
>> [!success] So stimmt es
>> $$
>> f\left(\tfrac{1}{2}x\right) \quad\Rightarrow\quad \text{in x-Richtung mit Faktor } 2 \text{ gestreckt}
>> $$

> [!failure]- Häufiger Fehler: Klammer vergessen
> $$
> f(x - 3) = \sqrt{x} - 3
> $$
> Das stimmt nicht, weil $x - 3$ **komplett** für $x$ eingesetzt wird, also unter die Wurzel gehört.
> $\sqrt{x} - 3$ wäre eine Verschiebung nach unten.
>
>> [!success] So stimmt es
>> $$
>> f(x - 3) = \sqrt{x - 3}
>> $$

## Check dich

- Erkläre mit eigenen Worten, warum $f(x - 2)$ den Graphen nach **rechts** verschiebt.
- Was ist der Unterschied zwischen $2 \cdot f(x)$ und $f(2x)$? Prüfe es mit einer kleinen Wertetabelle für
  $f(x) = \sqrt{x}$.
- Finde eine Transformation, bei der der Punkt $(0 \mid 0)$ an seiner Stelle bleibt, und eine, bei der er
  wandert.

> [!success]- Mögliche Antworten
> - Damit in der Klammer derselbe Wert steht wie vorher bei $x$, muss man jetzt eine um 2 größere Zahl
>   einsetzen. Alle Funktionswerte kommen also 2 Stellen später, weiter rechts.
> - $2 \cdot f(x)$ verdoppelt die y-Werte (Streckung in y-Richtung), $f(2x)$ halbiert die Abstände zur
>   y-Achse (Stauchung in x-Richtung mit $\frac{1}{2}$). Für $x = 4$: $2 \cdot \sqrt{4} = 4$, aber
>   $\sqrt{2 \cdot 4} = \sqrt{8} \approx 2{,}83$.
> - Streckungen und Spiegelungen lassen $(0 \mid 0)$ an seiner Stelle, Verschiebungen nicht.

## Üben und Abi-Bezug

- Aufgaben: [[Transformation von Funktionsgraphen Übungen]]
- Einordnung in die Abi-Checkliste: [[Checklist Abi]]
- Grundlagen: [[Was ist eine Funktion]], [[Wurzeln]]
- Verwandt: [[Scheitelform]], [[Funktionsterm aufstellen]]
