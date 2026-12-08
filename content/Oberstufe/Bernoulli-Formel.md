---
tags:
  - Oberstufe
  - Stochastik
  - Erklärung
draft: true
created: 2026-12-08
aliases:
  - Bernoulli-Formel
  - Bernoulli-Kette
  - Bernoulli-Experiment
  - Binomialverteilung
---

%%
Herkunft: Pipeline-Eingang Extra/Eingang/2026-12-08-b1c08c99 (Tafelfoto + Sprachnachricht des Inhabers).
Alle Zahlen selbst nachgerechnet. Tafelwert P(X ≤ 13) ≈ 50 % korrigiert (richtig: P(X ≤ 12) ≈ 51,1 %).
%%

Ein Glücksrad, eine Münze, ein Freiwurf: Immer wenn du dasselbe Experiment mehrmals unabhängig wiederholst und dich nur fragst „Treffer oder nicht?", hilft dir die Bernoulli-Formel. Mit ihr berechnest du, wie wahrscheinlich genau $k$ Treffer sind. Sie steckt in fast jeder Stochastik-Aufgabe im Abi.

Wir schauen uns das an einem Beispiel an, das sich durch die ganze Seite zieht:

> [!example]+ Das Glücksrad
> Ein Glücksrad hat einen Gewinnsektor. Bei jeder Drehung gewinnst du mit der Wahrscheinlichkeit $p = \frac14$.
> Das Rad wird **50-mal** gedreht. $X$ ist die Anzahl der Gewinne.

## Erst mal Bauchgefühl

Bevor wir irgendetwas rechnen: **Was schätzt du, wie oft du bei 50 Drehungen gewinnst?** Überleg kurz selbst.

Jedes vierte Mal gewinnst du, also ungefähr

$$
50 \cdot \frac14 = 12{,}5
$$

Mal. 12,5 Treffer gibt es natürlich nicht. Am wahrscheinlichsten sind also Werte um 12 oder 13 herum. Dass du nur 2-mal gewinnst oder sogar 40-mal, ist zwar möglich, aber sehr unwahrscheinlich.

Die 12,5 heißt **Erwartungswert** $\mu = n \cdot p$. Das ist der Wert, den du „im Schnitt" erwartest, wenn du die 50 Drehungen sehr oft wiederholst.

> [!tip]+ Überraschung
> Selbst der wahrscheinlichste Wert $k = 12$ tritt nur mit etwa **13 %** auf. Bei 50 Drehungen verteilt sich die Wahrscheinlichkeit auf viele mögliche Trefferzahlen. Ziemlich sicher ist nur: Du landest in der Nähe von 12. Zwischen 10 und 15 Gewinnen liegst du mit etwa 67 %.

## Die Bernoulli-Formel

> [!info]+ Definition
> Ein **Bernoulli-Experiment** hat genau zwei Ausgänge: Treffer (Wahrscheinlichkeit $p$) oder Niete (Wahrscheinlichkeit $1-p$).
> Wird es $n$-mal unabhängig wiederholt, heißt das **Bernoulli-Kette** der Länge $n$. Die Anzahl $X$ der Treffer ist dann **binomialverteilt**, kurz $X \sim B(n;\,p)$.
>
> Die Wahrscheinlichkeit für genau $k$ Treffer ist
>
> $$
> P(X = k) = \binom{n}{k} \cdot p^k \cdot (1-p)^{n-k}
> $$

## Warum funktioniert das?

Nimm eine ganz bestimmte Reihenfolge, zum Beispiel: erst 12 Gewinne, dann 38 Nieten.

- Jeder Gewinn hat die Wahrscheinlichkeit $\frac14$, also für alle 12 zusammen $\left(\frac14\right)^{12}$.
- Jede Niete hat $\frac34$, also für alle 38 zusammen $\left(\frac34\right)^{38}$.

Diese eine Reihenfolge hat also die Wahrscheinlichkeit $\left(\frac14\right)^{12} \cdot \left(\frac34\right)^{38}$ (Pfadregel: entlang des Pfades multiplizieren).

Die 12 Gewinne können aber an ganz verschiedenen Stellen unter den 50 Drehungen liegen. Wie viele Möglichkeiten es gibt, 12 Plätze aus 50 auszuwählen, sagt dir der **Binomialkoeffizient** $\binom{50}{12}$. Jede dieser Reihenfolgen ist gleich wahrscheinlich, also wird einfach malgenommen (Summenregel: gleiche Pfade addieren).

$$
P(X=12) = \underbrace{\binom{50}{12}}_{\text{Anzahl Reihenfolgen}} \cdot \underbrace{\left(\tfrac14\right)^{12}\cdot\left(\tfrac34\right)^{38}}_{\text{eine Reihenfolge}}
$$

## Vorgehen

1. Prüfen: Gibt es nur Treffer/Niete, bleibt $p$ gleich, sind die Versuche unabhängig? Dann ist es eine Bernoulli-Kette.
2. $n$, $p$ und das gesuchte $k$ aufschreiben.
3. Genau $k$ Treffer: Bernoulli-Formel. Höchstens, mindestens, zwischen: kumulierte Wahrscheinlichkeit (siehe unten).
4. Ausrechnen mit dem Taschenrechner, Ergebnis in Prozent angeben.

## Beispiel: genau 11 und genau 12 Gewinne

> [!example]+ Beispiel
> Wie wahrscheinlich ist es, bei 50 Drehungen genau 11-mal zu gewinnen? Und genau 12-mal?
>
>> [!success]- Lösung anzeigen
>> $n = 50$, $p = \frac14$.
>>
>> $$
>> P(X=11) = \binom{50}{11}\cdot\left(\tfrac14\right)^{11}\cdot\left(\tfrac34\right)^{39} \approx \boxed{11{,}94\,\%}
>> $$
>>
>> $$
>> P(X=12) = \binom{50}{12}\cdot\left(\tfrac14\right)^{12}\cdot\left(\tfrac34\right)^{38} \approx \boxed{12{,}94\,\%}
>> $$
>>
>> Das passt zum Bauchgefühl: 12 ist der wahrscheinlichste Wert, 11 ist knapp dahinter.

## Das Histogramm

Rechnest du $P(X=k)$ für alle $k$ von 0 bis 50 aus und zeichnest jede Wahrscheinlichkeit als Balken, bekommst du das **Histogramm** der Verteilung:

| $k$ | 7 | 8 | 9 | 10 | 11 | **12** | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|
| $P(X=k)$ | 2,6 % | 4,6 % | 7,2 % | 9,9 % | 11,9 % | **12,9 %** | 12,6 % | 11,1 % | 8,9 % | 6,5 % |

Das fällt dir auf:

- Der höchste Balken steht bei $k = 12$, direkt neben dem Erwartungswert $12{,}5$.
- Links und rechts davon werden die Balken schnell kleiner. Ab etwa $k = 25$ sind sie so klein, dass du sie gar nicht mehr siehst, obwohl die x-Achse bis 50 geht.
- Die Verteilung ist leicht schief: Links ist weniger Platz (bis 0) als rechts (bis 50).

> [!tip]+ Selbst ausprobieren
> Auf der Seite **[[Histogramm]]** findest du ein GeoGebra-Applet zur Binomialverteilung. Stell dort $n = 50$ und $p = 0{,}25$ ein und vergleiche mit der Tabelle oben. Dann verändere $p$ (zum Beispiel auf $0{,}5$ oder $0{,}8$) und beobachte, wie der höchste Balken mitwandert: Er bleibt immer in der Nähe von $n \cdot p$.

## Kumulierte Wahrscheinlichkeit: höchstens, mindestens

Oft ist nicht nach *genau* $k$ Treffern gefragt, sondern nach *höchstens* $k$. Dann addierst du alle Balken von 0 bis $k$. Das heißt **kumulierte Wahrscheinlichkeit**.

> [!example]+ Höchstens 11-mal gewinnen
> Wie wahrscheinlich ist es, bei 50 Drehungen höchstens 11-mal zu gewinnen?
>
>> [!success]- Lösung anzeigen
>> $$
>> P(X \le 11) = P(X=0) + P(X=1) + \ldots + P(X=10) + P(X=11) \approx \boxed{38{,}2\,\%}
>> $$
>>
>> Zwölf Bernoulli-Formeln von Hand willst du nicht ausrechnen. Dafür hat dein Taschenrechner eine Funktion für die kumulierte Binomialverteilung (mit $n = 50$, $p = 0{,}25$, $k = 11$).

Ein paar Werte zum Orientieren:

| $k$ | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|
| $P(X \le k)$ | 16,4 % | 26,2 % | 38,2 % | 51,1 % | 63,7 % | 74,8 % |

Die 50-%-Marke wird also bei $k = 12$ überschritten: Mit etwa 51 % gewinnst du höchstens 12-mal. Und natürlich ist $P(X \le 50) = 100\,\%$, denn mehr als 50 Gewinne gehen nicht.

> [!info]+ Mindestens: über das Gegenereignis
> „Mindestens 10" ist das Gegenteil von „höchstens 9". Deshalb:
>
> $$
> P(X \ge 10) = 1 - P(X \le 9) \approx 1 - 0{,}164 = \boxed{83{,}6\,\%}
> $$
>
> Und weil es nur ganze Trefferzahlen gibt, ist „mehr als 9" dasselbe wie „mindestens 10": $P(X > 9) = P(X \ge 10)$.

## Typische Fehler

> [!failure]- Häufiger Fehler
> $$
> P(X \ge 10) = 1 - P(X \le 10)
> $$
> Das stimmt nicht, weil der Balken bei $k = 10$ dann in keinem der beiden Teile vorkommt. „Mindestens 10" enthält die 10, also darf das Gegenereignis die 10 nicht enthalten.
>
>> [!success] So stimmt es
>> $$
>> P(X \ge 10) = 1 - P(X \le 9)
>> $$

> [!failure]- Häufiger Fehler
> „Der Erwartungswert ist 12,5, also gewinne ich ziemlich sicher 12- oder 13-mal."
>
> Das stimmt nicht, weil $P(X=12) + P(X=13) \approx 25{,}5\,\%$ ist. Der Erwartungswert sagt dir, wo die Verteilung ihre Mitte hat, nicht, was sicher passiert.

## Check dich

- Erkläre mit eigenen Worten, was der Binomialkoeffizient in der Bernoulli-Formel zählt.
- Finde selbst ein Beispiel für eine Bernoulli-Kette und eines, das keine ist (Tipp: Ziehen ohne Zurücklegen). Begründe.
- Begründe, warum $P(X > 9) = P(X \ge 10)$ gilt, und schreibe $P(X < 15)$ genauso als „höchstens"-Wahrscheinlichkeit.
- Wo liegt beim Glücksrad mit $p = \frac14$ und $n = 100$ ungefähr der höchste Balken? Prüf es im Applet auf [[Histogramm]].

## Üben und Abi-Bezug

- Ableseaufgaben zu Histogrammen: [[Histogramm]]
- Einordnung in die Abi-Checkliste: [[Checklist Abi]] (Binomialverteilung, Bernoulli-Formel)
