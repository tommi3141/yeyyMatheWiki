---
title: LGS Übungen
tags:
  - Oberstufe
  - Algebra
  - Aufgaben
draft: true
created: 2026-12-07
aliases:
  - LGS Übungen
  - Aufgaben zu LGS
  - Aufgaben zum Gauß-Verfahren
---

%%
Herkunft: Foto-Pipeline 2026-12-07 (Extra/Eingang/2026-12-07-0f23fc02). Alle Aufgaben selbst ausgedacht und selbst gerechnet.
Bewusst NICHT übernommen: die Gauß-Aufgabe von Tafelfoto 2 (stammt laut Inhaber aus einem Lehrbuch).
%%

Die Regeln stehen in [[LGS]] (Einstieg mit zwei Unbekannten) und [[Gauß-Verfahren]] (drei Unbekannte). Hier geht es ums Üben.

Rechne die Aufgaben erst selbst, bevor du die Lösung aufklappst.

## Teil 1: Zwei Unbekannte

> [!note] Aufgabe 1
> Im Schreibwarenladen kosten 3 Hefte und 1 Stift zusammen 7 €. Gib drei verschiedene mögliche Preise für ein Heft und einen Stift an. Warum kannst du den echten Preis nicht bestimmen?
>
>> [!tip]- Tipp, falls du hängst
>> Stell die Gleichung mit $h$ (Heft) und $s$ (Stift) auf. Wähle einen Preis für $h$ und rechne $s$ aus.
>
>> [!success]- Lösung anzeigen
>> Gleichung: $3h + s = 7$, also $s = 7 - 3h$. Zum Beispiel:
>>
>> - $h = 1$ €, $s = 4$ € (Probe: $3 + 4 = 7$ ✓)
>> - $h = 2$ €, $s = 1$ € (Probe: $6 + 1 = 7$ ✓)
>> - $h = 1{,}50$ €, $s = 2{,}50$ € (Probe: $4{,}50 + 2{,}50 = 7$ ✓)
>>
>> Mit nur einer Gleichung gibt es unendlich viele Lösungen. Man bräuchte einen zweiten Einkauf.

> [!note] Aufgabe 2
> Löse durch Abziehen der Gleichungen.
>
> a) $\begin{aligned} \text{I:}\quad 3a + 2b &= 13 \\ \text{II:}\quad 2a + 2b &= 10 \end{aligned}$
>
> b) Im Kino zahlen 2 Erwachsene und 3 Kinder zusammen 31 €. 2 Erwachsene und 1 Kind zahlen 23 €. Was kostet eine Karte für Erwachsene, was eine für Kinder?
>
>> [!tip]- Tipp, falls du hängst
>> Was ist in beiden Gleichungen gleich? Das verschwindet beim Abziehen.
>
>> [!success]- Lösung anzeigen
>> **a)** $$
>> \begin{aligned}
>> \text{I} - \text{II:}\quad a &= 3 \\
>> \text{in II:}\quad 2\cdot 3 + 2b &= 10 \;\Rightarrow\; 2b = 4 \;\Rightarrow\; b = 2
>> \end{aligned}
>> \qquad \boxed{a = 3,\; b = 2}
>> $$
>> Probe: $9 + 4 = 13$ ✓, $6 + 4 = 10$ ✓
>>
>> **b)** $e$ = Preis Erwachsene, $k$ = Preis Kinder.
>> $$
>> \begin{aligned}
>> \text{I:}\quad 2e + 3k &= 31 \\
>> \text{II:}\quad 2e + k &= 23 \\
>> \text{I} - \text{II:}\quad 2k &= 8 \;\Rightarrow\; k = 4 \\
>> \text{in II:}\quad 2e + 4 &= 23 \;\Rightarrow\; 2e = 19 \;\Rightarrow\; e = 9{,}5
>> \end{aligned}
>> $$
>> $\boxed{\text{Erwachsene } 9{,}50\text{ €, Kinder } 4\text{ €}}$. Probe: $19 + 12 = 31$ ✓, $19 + 4 = 23$ ✓

> [!note] Aufgabe 3
> Hier musst du erst eine Gleichung mit einer Zahl multiplizieren, bevor sich etwas weghebt.
>
> a) $\begin{aligned} \text{I:}\quad x + y &= 5 \\ \text{II:}\quad 3x + 2y &= 12 \end{aligned}$
>
> b) $\begin{aligned} \text{I:}\quad 2x + 3y &= 12 \\ \text{II:}\quad 3x - y &= 7 \end{aligned}$
>
>> [!tip]- Tipp, falls du hängst
>> a) Mach aus $y$ in Gleichung I ein $2y$. b) Mach aus $-y$ in Gleichung II ein $-3y$, dann hebt es sich mit $+3y$ weg.
>
>> [!success]- Lösung anzeigen
>> **a)** $$
>> \begin{aligned}
>> 2\cdot\text{I:}\quad 2x + 2y &= 10 \\
>> \text{II} - 2\cdot\text{I:}\quad x &= 2 \\
>> \text{in I:}\quad 2 + y &= 5 \;\Rightarrow\; y = 3
>> \end{aligned}
>> \qquad \boxed{x = 2,\; y = 3}
>> $$
>> Probe: $2 + 3 = 5$ ✓, $6 + 6 = 12$ ✓
>>
>> **b)** $$
>> \begin{aligned}
>> 3\cdot\text{II:}\quad 9x - 3y &= 21 \\
>> \text{I} + 3\cdot\text{II:}\quad 11x &= 33 \;\Rightarrow\; x = 3 \\
>> \text{in II:}\quad 9 - y &= 7 \;\Rightarrow\; y = 2
>> \end{aligned}
>> \qquad \boxed{x = 3,\; y = 2}
>> $$
>> Probe: $6 + 6 = 12$ ✓, $9 - 2 = 7$ ✓

## Teil 2: Gauß-Verfahren mit drei Unbekannten

> [!note] Aufgabe 4
> Das LGS hat schon Stufenform. Setze rückwärts ein.
>
> $$
> \begin{aligned}
> \text{I:}\quad x_1 + x_2 + x_3 &= 6 \\
> \text{II:}\quad x_2 + 2x_3 &= 8 \\
> \text{III:}\quad 3x_3 &= 9
> \end{aligned}
> $$
>
>> [!success]- Lösung anzeigen
>> $$
>> \begin{aligned}
>> \text{aus III:}\quad x_3 &= 3 \\
>> \text{in II:}\quad x_2 + 6 &= 8 \;\Rightarrow\; x_2 = 2 \\
>> \text{in I:}\quad x_1 + 2 + 3 &= 6 \;\Rightarrow\; x_1 = 1
>> \end{aligned}
>> \qquad \boxed{x_1 = 1,\; x_2 = 2,\; x_3 = 3}
>> $$

> [!note] Aufgabe 5
> Löse mit dem Gauß-Verfahren (ausgeschrieben).
>
> $$
> \begin{aligned}
> \text{I:}\quad x_1 + x_2 + x_3 &= 2 \\
> \text{II:}\quad 2x_1 - x_2 + x_3 &= 7 \\
> \text{III:}\quad x_1 + 3x_2 - x_3 &= -8
> \end{aligned}
> $$
>
>> [!tip]- Tipp, falls du hängst
>> Rechne $\text{II} - 2\cdot\text{I}$ und $\text{III} - \text{I}$. Die neue Zeile III kannst du danach durch 2 teilen.
>
>> [!success]- Lösung anzeigen
>> **$x_1$ eliminieren:**
>> $$
>> \begin{aligned}
>> \text{II} - 2\cdot\text{I:}\quad -3x_2 - x_3 &= 7 - 4 = 3 \\
>> \text{III} - \text{I:}\quad 2x_2 - 2x_3 &= -8 - 2 = -10 \quad |:2 \\
>> x_2 - x_3 &= -5
>> \end{aligned}
>> $$
>> **$x_2$ eliminieren:** $3\cdot\text{III} + \text{II}$:
>> $$
>> (3 - 3)x_2 + (-3 - 1)x_3 = -15 + 3 \;\Rightarrow\; -4x_3 = -12 \;\Rightarrow\; x_3 = 3
>> $$
>> **Rückwärts einsetzen:**
>> $$
>> \begin{aligned}
>> x_2 - 3 &= -5 \;\Rightarrow\; x_2 = -2 \\
>> x_1 + (-2) + 3 &= 2 \;\Rightarrow\; x_1 = 1
>> \end{aligned}
>> \qquad \boxed{x_1 = 1,\; x_2 = -2,\; x_3 = 3}
>> $$
>> Probe: I $1 - 2 + 3 = 2$ ✓, II $2 + 2 + 3 = 7$ ✓, III $1 - 6 - 3 = -8$ ✓

> [!note] Aufgabe 6
> Löse mit dem Gauß-Verfahren in Matrixschreibweise.
>
> $$
> \begin{aligned}
> \text{I:}\quad 2x_2 + x_3 &= 8 \\
> \text{II:}\quad x_1 + x_2 + x_3 &= 5 \\
> \text{III:}\quad 3x_1 + x_2 + x_3 &= 3
> \end{aligned}
> $$
>
>> [!tip]- Tipp, falls du hängst
>> In Zeile I fehlt $x_1$, dort steht also eine $0$. Vertausche zuerst I und II.
>
>> [!success]- Lösung anzeigen
>> $$
>> \left(\begin{array}{ccc|c} 0 & 2 & 1 & 8 \\ 1 & 1 & 1 & 5 \\ 3 & 1 & 1 & 3 \end{array}\right)
>> \xrightarrow{\text{I} \leftrightarrow \text{II}}
>> \left(\begin{array}{ccc|c} 1 & 1 & 1 & 5 \\ 0 & 2 & 1 & 8 \\ 3 & 1 & 1 & 3 \end{array}\right)
>> \xrightarrow{\text{III} - 3\cdot\text{I}}
>> \left(\begin{array}{ccc|c} 1 & 1 & 1 & 5 \\ 0 & 2 & 1 & 8 \\ 0 & -2 & -2 & -12 \end{array}\right)
>> \xrightarrow{\text{III} + \text{II}}
>> \left(\begin{array}{ccc|c} 1 & 1 & 1 & 5 \\ 0 & 2 & 1 & 8 \\ 0 & 0 & -1 & -4 \end{array}\right)
>> $$
>> Rückwärts einsetzen:
>> $$
>> \begin{aligned}
>> -x_3 &= -4 \;\Rightarrow\; x_3 = 4 \\
>> 2x_2 + 4 &= 8 \;\Rightarrow\; x_2 = 2 \\
>> x_1 + 2 + 4 &= 5 \;\Rightarrow\; x_1 = -1
>> \end{aligned}
>> \qquad \boxed{x_1 = -1,\; x_2 = 2,\; x_3 = 4}
>> $$
>> Probe: I $4 + 4 = 8$ ✓, II $-1 + 2 + 4 = 5$ ✓, III $-3 + 2 + 4 = 3$ ✓

## Teil 3: Anwenden und Sonderfälle

> [!note] Aufgabe 7
> Drei Personen kaufen am Obststand ein:
>
> - Person 1: 2 Äpfel, 3 Bananen, 1 Kiwi für 2,20 €
> - Person 2: 1 Apfel, 2 Bananen, 2 Kiwis für 2,00 €
> - Person 3: 3 Äpfel, 1 Banane, 2 Kiwis für 2,50 €
>
> Was kostet jede Obstsorte?
>
>> [!tip]- Tipp, falls du hängst
>> Nimm Person 2 als erste Zeile, weil dort $1$ Apfel steht.
>
>> [!success]- Lösung anzeigen
>> $a$ = Apfel, $b$ = Banane, $k$ = Kiwi (in €). Person 2 nach oben:
>> $$
>> \begin{aligned}
>> \text{I:}\quad a + 2b + 2k &= 2{,}00 \\
>> \text{II:}\quad 2a + 3b + k &= 2{,}20 \\
>> \text{III:}\quad 3a + b + 2k &= 2{,}50
>> \end{aligned}
>> $$
>> **$a$ eliminieren:**
>> $$
>> \begin{aligned}
>> \text{II} - 2\cdot\text{I:}\quad -b - 3k &= 2{,}20 - 4{,}00 = -1{,}80 \quad |\cdot(-1) \\
>> b + 3k &= 1{,}80 \\
>> \text{III} - 3\cdot\text{I:}\quad -5b - 4k &= 2{,}50 - 6{,}00 = -3{,}50 \quad |\cdot(-1) \\
>> 5b + 4k &= 3{,}50
>> \end{aligned}
>> $$
>> **$b$ eliminieren:** $\text{III} - 5\cdot\text{II}$:
>> $$
>> (4 - 15)k = 3{,}50 - 9{,}00 \;\Rightarrow\; -11k = -5{,}50 \;\Rightarrow\; k = 0{,}50
>> $$
>> **Rückwärts einsetzen:**
>> $$
>> \begin{aligned}
>> b + 1{,}50 &= 1{,}80 \;\Rightarrow\; b = 0{,}30 \\
>> a + 0{,}60 + 1{,}00 &= 2{,}00 \;\Rightarrow\; a = 0{,}40
>> \end{aligned}
>> $$
>> $\boxed{\text{Apfel } 0{,}40\text{ €, Banane } 0{,}30\text{ €, Kiwi } 0{,}50\text{ €}}$
>>
>> Probe: $0{,}80 + 0{,}90 + 0{,}50 = 2{,}20$ ✓, $0{,}40 + 0{,}60 + 1{,}00 = 2{,}00$ ✓, $1{,}20 + 0{,}30 + 1{,}00 = 2{,}50$ ✓

> [!note] Aufgabe 8
> Wie viele Lösungen hat das LGS? Begründe.
>
> a) $\begin{aligned} \text{I:}\quad x + y &= 3 \\ \text{II:}\quad 2x + 2y &= 6 \end{aligned}$
>
> b) $\begin{aligned} \text{I:}\quad x + y &= 3 \\ \text{II:}\quad 2x + 2y &= 7 \end{aligned}$
>
>> [!tip]- Tipp, falls du hängst
>> Rechne $\text{II} - 2\cdot\text{I}$ und schau, was übrig bleibt.
>
>> [!success]- Lösung anzeigen
>> **a)** $\text{II} - 2\cdot\text{I:}\; 0 = 6 - 6 = 0$. Das stimmt immer, Gleichung II sagt also nichts Neues (sie ist nur Gleichung I mal 2). Es gibt **unendlich viele Lösungen**: Jedes Paar mit $y = 3 - x$, zum Beispiel $(1 \mid 2)$ oder $(0 \mid 3)$.
>>
>> **b)** $\text{II} - 2\cdot\text{I:}\; 0 = 7 - 6 = 1$. Das ist ein Widerspruch, also gibt es **keine Lösung**. Im Einkaufsbild: doppelt so viel Obst, aber nicht doppelt so viel Geld, das kann nicht sein.
