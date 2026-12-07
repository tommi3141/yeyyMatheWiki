---
tags:
  - Oberstufe
  - Algebra
  - Erklärung
draft: true
created: 2026-12-07
aliases:
  - Gauß-Algorithmus
  - Gaußverfahren
  - Gauss-Verfahren
---

%%
Herkunft: Tafelfoto 2 + Sprachnachricht, Extra/Eingang/2026-12-07-0f23fc02.
Die Tafelaufgabe stammt laut Inhaber aus einem Lehrbuch und wurde bewusst NICHT übernommen.
Das Beispiel unten ist selbst ausgedacht (Lösung (2 | -1 | 3)) und selbst gerechnet.
%%

Ein LGS mit zwei Unbekannten löst du noch gut mit Hinschauen, wie beim Einkauf von Äpfeln und Bananen in [[LGS]]. Bei drei Gleichungen mit drei Unbekannten $x_1, x_2, x_3$ verliert man ohne Plan schnell den Überblick. Das **Gauß-Verfahren** ist so ein Plan: Es funktioniert immer gleich, und genau so lösen auch Computer riesige Gleichungssysteme. Im Abi brauchst du es zum Beispiel, wenn du einen Funktionsterm aus Bedingungen aufstellen sollst oder Schnittpunkte in der Vektorgeometrie berechnest.

> [!info]+ Definition
> Beim **Gauß-Verfahren** formst du das LGS mit den drei erlaubten Umformungen (addieren/subtrahieren, vertauschen, mit einer Zahl $\neq 0$ multiplizieren) so lange um, bis es **Stufenform** hat:
>
> $$
> \begin{aligned}
> \square\, x_1 + \square\, x_2 + \square\, x_3 &= \square \\
> \square\, x_2 + \square\, x_3 &= \square \\
> \square\, x_3 &= \square
> \end{aligned}
> $$
>
> Dann liest du $x_3$ aus der letzten Zeile ab und setzt **rückwärts** ein.

## Idee

Warum gerade diese Treppe? In der letzten Zeile steht nur noch **eine** Unbekannte, die kannst du sofort ausrechnen. In der mittleren stehen dann nur noch zwei, von denen du eine schon kennst. Und so weiter nach oben. Das Ziel ist also, Unbekannte Schritt für Schritt **wegzumachen** (zu eliminieren), genau wie beim Äpfel-Bananen-Beispiel, als beim Abziehen die Bananen verschwunden sind.

Die Umformungen sind dieselben wie in [[LGS#Was wir mit den Gleichungen machen dürfen]].

## Vorgehen

1. **Sortieren:** Wenn möglich, eine Zeile mit $1\,x_1$ (oder $-1\,x_1$) nach oben tauschen. Das macht die Rechnung leichter.
2. **$x_1$ eliminieren:** Zeile II und III jeweils mit einem Vielfachen von Zeile I verrechnen, sodass vor $x_1$ eine $0$ steht.
3. **$x_2$ eliminieren:** Zeile III mit einem Vielfachen von Zeile II verrechnen, sodass vor $x_2$ eine $0$ steht. Jetzt hast du die Stufenform.
4. **Rückwärts einsetzen:** $x_3$ ausrechnen, in II einsetzen, dann beides in I einsetzen.
5. **Probe:** Lösung in die **ursprünglichen** Gleichungen einsetzen.

## Beispiel ausgeschrieben

> [!example]+ Beispiel
> Löse das LGS:
>
> $$
> \begin{aligned}
> \text{I:}\quad 2x_1 + 3x_2 + x_3 &= 4 \\
> \text{II:}\quad -x_1 + x_2 + 2x_3 &= 3 \\
> \text{III:}\quad x_1 + 2x_2 + 3x_3 &= 9
> \end{aligned}
> $$
>
>> [!success]- Lösung anzeigen
>> **Schritt 1: Sortieren.** Zeile III beginnt mit $1\,x_1$, also tauschen wir I und III:
>>
>> $$
>> \begin{aligned}
>> \text{I:}\quad x_1 + 2x_2 + 3x_3 &= 9 \\
>> \text{II:}\quad -x_1 + x_2 + 2x_3 &= 3 \\
>> \text{III:}\quad 2x_1 + 3x_2 + x_3 &= 4
>> \end{aligned}
>> $$
>>
>> **Schritt 2: $x_1$ eliminieren.** In II steht $-x_1$, dazu passt $+x_1$ aus I, also rechnen wir $\text{II} + \text{I}$. In III steht $2x_1$, also rechnen wir $\text{III} - 2\cdot\text{I}$:
>>
>> $$
>> \begin{aligned}
>> \text{II} + \text{I:}\quad (-1+1)x_1 + (1+2)x_2 + (2+3)x_3 &= 3 + 9 \\
>> 3x_2 + 5x_3 &= 12 \\[4pt]
>> \text{III} - 2\cdot\text{I:}\quad (2-2)x_1 + (3-4)x_2 + (1-6)x_3 &= 4 - 18 \\
>> -x_2 - 5x_3 &= -14
>> \end{aligned}
>> $$
>>
>> Neues System:
>>
>> $$
>> \begin{aligned}
>> \text{I:}\quad x_1 + 2x_2 + 3x_3 &= 9 \\
>> \text{II:}\quad 3x_2 + 5x_3 &= 12 \\
>> \text{III:}\quad -x_2 - 5x_3 &= -14
>> \end{aligned}
>> $$
>>
>> **Schritt 3: $x_2$ eliminieren.** Damit sich $3x_2$ und $-x_2$ wegheben, nehmen wir III mal 3 und addieren II:
>>
>> $$
>> \begin{aligned}
>> 3\cdot\text{III} + \text{II:}\quad (-3+3)x_2 + (-15+5)x_3 &= -42 + 12 \\
>> -10x_3 &= -30
>> \end{aligned}
>> $$
>>
>> Stufenform:
>>
>> $$
>> \begin{aligned}
>> \text{I:}\quad x_1 + 2x_2 + 3x_3 &= 9 \\
>> \text{II:}\quad 3x_2 + 5x_3 &= 12 \\
>> \text{III:}\quad -10x_3 &= -30
>> \end{aligned}
>> $$
>>
>> **Schritt 4: Rückwärts einsetzen.**
>>
>> $$
>> \begin{aligned}
>> \text{aus III:}\quad -10x_3 &= -30 \quad |:(-10) \quad\Rightarrow\quad x_3 = 3 \\
>> \text{in II:}\quad 3x_2 + 5\cdot 3 &= 12 \quad |-15 \\
>> 3x_2 &= -3 \quad |:3 \quad\Rightarrow\quad x_2 = -1 \\
>> \text{in I:}\quad x_1 + 2\cdot(-1) + 3\cdot 3 &= 9 \\
>> x_1 + 7 &= 9 \quad |-7 \quad\Rightarrow\quad x_1 = 2
>> \end{aligned}
>> $$
>>
>> $$
>> \boxed{x_1 = 2,\quad x_2 = -1,\quad x_3 = 3}
>> $$
>>
>> **Schritt 5: Probe** mit den ursprünglichen Gleichungen:
>> I: $2\cdot 2 + 3\cdot(-1) + 3 = 4$ ✓, II: $-2 + (-1) + 2\cdot 3 = 3$ ✓, III: $2 + 2\cdot(-1) + 3\cdot 3 = 9$ ✓

## Kürzer mit Matrix

Hast du gemerkt, wie oft du $x_1$, $x_2$, $x_3$ und $=$ hingeschrieben hast? Dabei ändern sich nur die **Zahlen**. Deshalb lässt man die Variablen weg und schreibt nur die Zahlen in eine **Matrix**. Jede Zeile ist eine Gleichung, jede Spalte gehört zu einer Unbekannten, hinter dem Strich steht die rechte Seite. Fehlt eine Unbekannte, schreibst du eine $0$.

Dasselbe Beispiel, ab dem Sortieren:

$$
\left(\begin{array}{ccc|c}
1 & 2 & 3 & 9 \\
-1 & 1 & 2 & 3 \\
2 & 3 & 1 & 4
\end{array}\right)
\begin{array}{l} \\ \text{II} + \text{I} \\ \text{III} - 2\cdot\text{I} \end{array}
\quad\to\quad
\left(\begin{array}{ccc|c}
1 & 2 & 3 & 9 \\
0 & 3 & 5 & 12 \\
0 & -1 & -5 & -14
\end{array}\right)
\begin{array}{l} \\ \\ 3\cdot\text{III} + \text{II} \end{array}
\quad\to\quad
\left(\begin{array}{ccc|c}
1 & 2 & 3 & 9 \\
0 & 3 & 5 & 12 \\
0 & 0 & -10 & -30
\end{array}\right)
$$

Unten links stehen jetzt lauter Nullen, das ist die Treppe. Die letzte Zeile bedeutet $-10x_3 = -30$, ab hier setzt du wie oben rückwärts ein.

## Wenn es nicht aufgeht

Nicht jedes LGS hat genau eine Lösung. Das merkst du an der letzten Zeile der Stufenform:

- Steht dort etwas wie $0 = 0$, ist eine Gleichung überflüssig: Es gibt **unendlich viele Lösungen** (wie bei Papas Einkauf allein).
- Steht dort etwas wie $0 = 5$, ist das ein Widerspruch: Es gibt **keine Lösung**.

## Typische Fehler

> [!failure]- Häufiger Fehler: rechte Seite vergessen
> $$
> \text{III} - 2\cdot\text{I:}\quad -x_2 - 5x_3 = 4 - 9 = -5
> $$
> Das stimmt nicht, weil die **ganze** Zeile I mal 2 genommen werden muss, also auch die rechte Seite $9$.
>
>> [!success] So stimmt es
>> $$
>> \text{III} - 2\cdot\text{I:}\quad -x_2 - 5x_3 = 4 - 2\cdot 9 = -14
>> $$

> [!failure]- Häufiger Fehler: Minus vor Minus
> $$
> (-1) - 2\cdot(-2) = -1 - 4 = -5
> $$
> Das stimmt nicht, weil Minus mal Minus Plus ergibt: $-2\cdot(-2) = +4$.
>
>> [!success] So stimmt es
>> $$
>> (-1) - 2\cdot(-2) = -1 + 4 = 3
>> $$

## Check dich

- Erklär mit eigenen Worten, warum die Stufenform das Ziel ist.
- Warum lohnt es sich, eine Zeile mit $1\,x_1$ nach oben zu tauschen?
- Denk dir ein LGS aus, bei dem am Ende $0 = 0$ herauskommt. Was bedeutet das?

## Üben und Abi-Bezug

- Einstieg und erlaubte Umformungen: [[LGS]]
- Aufgaben: [[LGS Übungen]]
- Einordnung in die Abi-Checkliste: [[Checklist Abi]]
