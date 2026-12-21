---
tags:
  - Oberstufe
  - Analysis
  - Erklärung
  - GeoGebra
draft: true
created: 2026-12-21
aliases:
  - Transformationen
  - Funktionen transformieren
  - Funktionen verschieben, strecken und spiegeln
  - Verschieben, Strecken und Spiegeln
---

%%
Erklär-Notiz zu Transformationen von Funktionen. Eigener Inhalt, keine übernommenen Quellen.
Herkunft: Sprachnachricht des Inhabers, Extra/Eingang/2026-12-21-2360e19c.
Applet: Der Inhaber erstellt dafür eine eigene .ggb-Datei im Stil von scheitelform.ggb / histogramm.ggb.
Sie existiert noch nicht. Sobald sie in GeoGebra/ liegt, den Embed unten aus dem Kommentar holen und
Dateinamen sowie Format anpassen.
%%

Du kennst die Normalparabel $y = x^2$. Wenn du sie verschieben, schmaler machen oder umdrehen
kannst, geht das genauso mit jeder anderen Funktion, egal ob $x^3$, $\sqrt{x}$ oder $\sin(x)$.
Dafür gibt es nur **vier Stellschrauben**. Im Abi brauchst du sie immer dann, wenn du einen Graphen
beschreiben oder einen Funktionsterm passend zu einem Graphen aufstellen sollst.

> [!info]+ Merksatz
> Aus einer Funktion $f$ entsteht durch Verschieben, Strecken und Spiegeln die Funktion
>
> $$
> g(x) = a \cdot f\big(b \cdot (x - c)\big) + d \qquad (a \neq 0,\ b \neq 0)
> $$
>
> - $a$ streckt oder staucht den Graphen in **y-Richtung**. Ist $a < 0$, wird er an der **x-Achse** gespiegelt.
> - $b$ streckt oder staucht den Graphen in **x-Richtung** (mit dem Faktor $\frac{1}{\lvert b \rvert}$). Ist $b < 0$, wird er an der **y-Achse** gespiegelt.
> - $c$ verschiebt den Graphen in **x-Richtung**.
> - $d$ verschiebt den Graphen in **y-Richtung**.

## Probier es selbst

Zieh an den Reglern und beobachte, was mit dem Graphen passiert. Die gestrichelte Linie ist die
Ausgangsfunktion $f$ zum Vergleich.

%% ![[transformation-von-funktionen.ggb|860x620]] %%

Versuch mit dem Applet diese Fragen zu beantworten:

1. Was passiert, wenn $a$ negativ wird?
2. Stell $b = 2$ und danach $b = 0{,}5$ ein. Wird der Graph schmaler oder breiter?
3. Stell $c = 3$ ein. In welche Richtung wandert der Graph, und warum steht in der Formel dann ein Minus?
4. Nimm als Ausgangsfunktion $f(x) = x^2$ und stell $b = -1$ ein. Warum siehst du keinen Unterschied?

> [!success]- Lösungen anzeigen
> 1. Der Graph wird an der **x-Achse gespiegelt**, also „auf den Kopf gestellt".
> 2. Bei $b = 2$ wird er **schmaler** (in x-Richtung um den Faktor $\frac{1}{2}$ gestaucht), bei $b = 0{,}5$ **breiter** (um den Faktor $2$ gestreckt).
> 3. Er wandert um 3 **nach rechts**. In der Formel steht $f(x - 3)$, siehe [[#Warum das funktioniert]].
> 4. $b = -1$ spiegelt an der y-Achse. Die Normalparabel ist aber achsensymmetrisch zur y-Achse, denn $(-x)^2 = x^2$. Gespiegelt sieht sie also genauso aus wie vorher.

## Was die vier Parameter machen

| Parameter | Bedeutung | Was du siehst |
|---|---|---|
| $\lvert a \rvert > 1$ | Streckung in y-Richtung | Graph wird „höher" bzw. steiler |
| $\lvert a \rvert < 1$ | Stauchung in y-Richtung | Graph wird „flacher" |
| $a < 0$ | Spiegelung an der x-Achse | Graph steht auf dem Kopf |
| $\lvert b \rvert > 1$ | Stauchung in x-Richtung | Graph wird schmaler |
| $\lvert b \rvert < 1$ | Streckung in x-Richtung | Graph wird breiter |
| $b < 0$ | Spiegelung an der y-Achse | links und rechts vertauscht |
| $c$ | Verschiebung in x-Richtung | $c > 0$ nach rechts, $c < 0$ nach links |
| $d$ | Verschiebung in y-Richtung | $d > 0$ nach oben, $d < 0$ nach unten |

Für $a = 1$, $b = 1$, $c = 0$ und $d = 0$ bekommst du genau die Ausgangsfunktion $f$ zurück.

> [!tip]- Kennst du schon: die Scheitelform
> Die [[Scheitelform]] $f(x) = a \cdot (x - d)^2 + e$ ist genau dieser Baukasten für die
> Normalparabel $x^2$, nur ohne $b$. Dort heißen die beiden Verschiebungen $d$ und $e$, hier $c$
> und $d$. Bei der Sinusfunktion siehst du dieselben vier Parameter in [[Funktionsterm aufstellen]].

## Warum das funktioniert

**Außerhalb der Klammer ($a$ und $d$):** Hier wird mit dem fertigen Funktionswert gerechnet. Jeder
y-Wert wird mit $a$ multipliziert und dann um $d$ erhöht. Das betrifft nur die y-Richtung, und es
passiert genau das, was dasteht: $+3$ heißt 3 nach oben.

**Innerhalb der Klammer ($b$ und $c$):** Hier wird am x-Wert gedreht, bevor $f$ überhaupt
rechnet. Und das wirkt „andersherum". Angenommen, $f$ hat an der Stelle $x = 0$ einen besonderen
Punkt, zum Beispiel den Scheitel. Bei $g(x) = f(x - 3)$ bekommt $f$ erst dann die $0$ geliefert,
wenn $x - 3 = 0$ ist, also bei $x = 3$. Der Punkt ist **nach rechts** gewandert, obwohl ein Minus
dasteht.

Mit $b$ ist es genauso: Bei $g(x) = f(2x)$ bekommt $f$ den Wert, den es früher bei $x = 4$ hatte,
schon bei $x = 2$. Alles passiert doppelt so früh, der Graph wird also **schmaler**, nicht breiter.

> [!info]+ Reihenfolge
> Bei $g(x) = a \cdot f\big(b \cdot (x - c)\big) + d$ gilt: **erst strecken und spiegeln ($a$, $b$), dann verschieben ($c$, $d$).**
> Ein Punkt $P(x_0 \mid y_0)$ auf dem Graphen von $f$ landet dann bei
>
> $$
> P'\left(\frac{x_0}{b} + c \;\middle|\; a \cdot y_0 + d\right)
> $$

## Beispiel

> [!example]+ Beispiel 1: Graph beschreiben
> Wie entsteht der Graph von $g(x) = -(x + 2)^3 + 1$ aus dem Graphen von $f(x) = x^3$?
>
>> [!success]- Lösung anzeigen
>> Zuerst in die Form $a \cdot f\big(b \cdot (x - c)\big) + d$ bringen:
>>
>> $$
>> g(x) = -1 \cdot \big(x - (-2)\big)^3 + 1 \quad\Rightarrow\quad a = -1,\ b = 1,\ c = -2,\ d = 1
>> $$
>>
>> - $a = -1$: Spiegelung an der x-Achse
>> - $c = -2$: Verschiebung um 2 nach **links**
>> - $d = 1$: Verschiebung um 1 nach **oben**
>>
>> Probe mit dem Ursprung $(0 \mid 0)$ von $f$: Er landet bei $(-2 \mid 1)$, und tatsächlich ist
>> $g(-2) = -(0)^3 + 1 = 1$.

> [!example]+ Beispiel 2: Funktionsterm aufstellen
> Der Graph von $f(x) = \sqrt{x}$ wird um den Faktor $2$ in y-Richtung gestreckt, an der x-Achse
> gespiegelt, danach um 3 nach rechts und um 1 nach oben verschoben. Gib den Funktionsterm an.
>
>> [!success]- Lösung anzeigen
>> Strecken und Spiegeln: $a = -2$. Verschieben: $c = 3$, $d = 1$. Also
>>
>> $$
>> \boxed{g(x) = -2\sqrt{x - 3} + 1}
>> $$
>>
>> Probe mit dem Startpunkt $(0 \mid 0)$ von $f$: Er landet bei $(3 \mid 1)$, und $g(3) = -2 \cdot 0 + 1 = 1$.
>> Der Punkt $(1 \mid 1)$ landet bei $(4 \mid -2 \cdot 1 + 1) = (4 \mid -1)$, und $g(4) = -2 \cdot 1 + 1 = -1$.

## Typische Fehler

> [!failure]- Häufiger Fehler: Plus in der Klammer heißt nach rechts
> $$
> g(x) = f(x + 2) \quad\Rightarrow\quad \text{2 nach rechts}
> $$
> Das stimmt nicht, weil $f$ den Wert von $x = 0$ jetzt schon bei $x = -2$ bekommt, denn $-2 + 2 = 0$.
>
>> [!success] So stimmt es
>> $$
>> g(x) = f\big(x - (-2)\big) \quad\Rightarrow\quad c = -2,\ \text{also 2 nach links}
>> $$

> [!failure]- Häufiger Fehler: b nicht ausgeklammert
> $$
> g(x) = (2x - 4)^2 \quad\Rightarrow\quad \text{4 nach rechts}
> $$
> Das stimmt nicht, weil die Verschiebung erst abgelesen werden darf, wenn $b$ vor die Klammer gezogen ist.
>
>> [!success] So stimmt es
>> $$
>> (2x - 4)^2 = \big(2 \cdot (x - 2)\big)^2 \quad\Rightarrow\quad b = 2,\ c = 2
>> $$
>> Der Graph wird in x-Richtung um den Faktor $\frac{1}{2}$ gestaucht und um **2** nach rechts verschoben.
>> Siehe auch [[Klammern und Ausklammern]].

> [!failure]- Häufiger Fehler: Faktor b streckt in x-Richtung
> $$
> g(x) = f(3x) \quad\Rightarrow\quad \text{dreimal so breit}
> $$
> Das stimmt nicht, weil $f$ jeden Wert schon bei einem Drittel des x-Werts erreicht.
>
>> [!success] So stimmt es
>> $$
>> g(x) = f(3x) \quad\Rightarrow\quad \text{in x-Richtung um den Faktor } \tfrac{1}{3} \text{ gestaucht, also schmaler}
>> $$

## Check dich

Kannst du den Begriff erklären, ein eigenes Beispiel finden und es begründen?

- Erkläre mit eigenen Worten, warum $f(x - 3)$ den Graphen nach **rechts** verschiebt.
- Spiegle $f(x) = x^2$ an der x-Achse und verschiebe den Graphen danach um 1 nach links und um 4
  nach unten. Wie lautet der neue Funktionsterm?
- Für $f(x) = x^3$ liefern $a = -1$ und $b = -1$ denselben Graphen. Warum?

> [!success]- Mögliche Lösungen
> - Zweite Frage: $g(x) = -(x + 1)^2 - 4$. Der Scheitel liegt bei $(-1 \mid -4)$, die Parabel ist nach unten geöffnet.
> - Dritte Frage: $(-x)^3 = -x^3$. Spiegeln an der y-Achse und an der x-Achse ergibt hier dasselbe, weil der Graph von $x^3$ punktsymmetrisch zum Ursprung ist.

## Üben und Abi-Bezug

- Die Parameter bei der Sinusfunktion: [[Funktionsterm aufstellen]]
- Der Spezialfall Parabel: [[Scheitelform]]
- Einordnung in die Abi-Checkliste: [[Checklist Abi]] (Funktionen manipulieren)
- [[GeoGebra]] — mehr zu den Applets auf dieser Website
