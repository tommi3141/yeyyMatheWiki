---
tags:
  - Oberstufe
  - Algebra
  - Erklärung
draft: true
created: 2025-09-22
aliases:
  - Lineare Gleichungssysteme
  - Lineares Gleichungssystem
---
Bevor draft = false gesetzt wird
- [ ] Footer Bearbeiten 
- [ ] Quellen richtig angegeben? 
- [ ] In richigen Ordner gepackt
- [ ] Genug Tags?
	- Stufe
	- Themenbereich




Beispiel Äpfel Bananen
$$
\begin{aligned}
2a + 2b &= 6 \\
a + 2b &= 5
\end{aligned}
$$

- Wir könne mit einer Gleichung nicht sagen, was was kostet. Aber wir können uns verschiedene kombinationen überlegen. 
- Wenn wir nur eine gleichung haben gibt es unendlich viele lösungen

- Wir können Gleichungen voneinander abziehen (also überlegen, was ist die Differenz von Mutter und Vater)

**Bei Matrizen:** 
Wir dürfen: 
- Zeilen miteinander tauschen (egal wer zuerst nach hause kommt)
- Mulitplizieren (doppeltes gekauft, doppeltes bezahlt)
- Bei dem Apfel Beispiel kommen wir dann auf das entsprechende Ergebniss (a =  und b= 1)

**Gauss Vervahren**
- 

Wenn wir das mit der Matrix machen können wir auch viel komplexere Probleme Lösen. Und das wird tatsächlich ob ihr es glaubt oder nicht auch so in der echten Welt angewendet. 

In der Schule machen wir es meistens so, dass wir mit 3 variablen und 3 gleichungen rechnen. 

%%
Ergänzt von der Foto-Pipeline am 2026-12-07 (Extra/Eingang/2026-12-07-0f23fc02, Tafelfoto 1 + Sprachnachricht).
Eigene Formulierung, keine fremden Texte übernommen. Die Stichpunkte oben sind unverändert.
Achtung: Oben stehen noch die alten Zahlen (6 € / 5 €), hier die Zahlen von der Tafel (10 € / 8 €).
%%

## Woher kommen lineare Gleichungssysteme?

Papa kommt vom Einkaufen nach Hause. Er hat **2 Äpfel und 2 Bananen** gekauft und dafür **10 €** bezahlt. Was kostet ein Apfel, was kostet eine Banane?

Nennen wir den Preis eines Apfels $a$ und den Preis einer Banane $b$ (in Euro). Dann wissen wir:

$$
2a + 2b = 10
$$

### Eine Gleichung reicht nicht

Probier ein paar Preise aus. Alle diese Möglichkeiten passen:

| Apfel $a$ | Banane $b$ | Probe $2a + 2b$ |
|---|---|---|
| 1 € | 4 € | $2 + 8 = 10$ ✓ |
| 2 € | 3 € | $4 + 6 = 10$ ✓ |
| 2,50 € | 2,50 € | $5 + 5 = 10$ ✓ |
| 4 € | 1 € | $8 + 2 = 10$ ✓ |

Und es gibt noch viel mehr, zum Beispiel $a = 1{,}20$ € und $b = 3{,}80$ €. Mit nur einer Gleichung gibt es **unendlich viele Lösungen**. Wir können also nicht sagen, was ein Apfel wirklich kostet.

### Eine zweite Gleichung macht es eindeutig

Jetzt kommt Mama nach Hause. Sie hat **1 Apfel und 2 Bananen** gekauft und **8 €** bezahlt:

$$
\begin{aligned}
\text{I:}\quad 2a + 2b &= 10 \quad \text{(Papa)}\\
\text{II:}\quad a + 2b &= 8 \quad \text{(Mama)}
\end{aligned}
$$

Zwei Gleichungen mit denselben zwei Unbekannten, die gleichzeitig stimmen sollen: Das ist ein **lineares Gleichungssystem**, kurz **LGS**.

Vergleich mal die beiden Einkäufe: Die Bananen sind gleich (je 2 Stück). Papa hat aber **einen Apfel mehr** gekauft und **2 € mehr** bezahlt. Der eine Apfel muss also genau diese 2 € kosten. Genau das passiert, wenn du die Gleichungen voneinander abziehst:

$$
\begin{aligned}
\text{I} - \text{II:}\quad (2a - a) + (2b - 2b) &= 10 - 8 \\
a &= 2
\end{aligned}
$$

Jetzt setzt du $a = 2$ in Gleichung II ein:

$$
\begin{aligned}
2 + 2b &= 8 \quad &&|-2 \\
2b &= 6 \quad &&|:2 \\
b &= 3
\end{aligned}
$$

Ein Apfel kostet $\boxed{a = 2\text{ €}}$, eine Banane $\boxed{b = 3\text{ €}}$.

**Probe:** Papa $2\cdot 2 + 2\cdot 3 = 10$ ✓, Mama $2 + 2\cdot 3 = 8$ ✓. Von den unendlich vielen Möglichkeiten in der Tabelle oben passt nur noch eine zu beiden Einkäufen.

> [!info]+ Definition
> Ein **lineares Gleichungssystem (LGS)** besteht aus mehreren Gleichungen mit denselben Unbekannten. Die Unbekannten kommen nur mit Zahlen multipliziert und addiert vor (kein $a^2$, kein $a \cdot b$). Eine **Lösung** sind Werte für alle Unbekannten, die **alle** Gleichungen gleichzeitig erfüllen.

### Was wir mit den Gleichungen machen dürfen

Jede Gleichung ist wie ein Kassenzettel. Damit wird klar, warum diese drei Regeln erlaubt sind:

> [!info]+ Basiswissen: Erlaubte Umformungen
> 1. **Gleichungen addieren oder subtrahieren.** Legst du Papas und Mamas Einkauf zusammen, haben beide zusammen 3 Äpfel und 4 Bananen für 18 € gekauft: $\text{I} + \text{II:}\; 3a + 4b = 18$. Ziehst du sie voneinander ab, bekommst du den Unterschied: $\text{I} - \text{II:}\; a = 2$.
> 2. **Gleichungen vertauschen.** Es ist egal, wer zuerst nach Hause kommt.
> 3. **Eine Gleichung mit einer Zahl (ungleich 0) multiplizieren oder durch sie teilen.** Hätte Papa dreimal so viel gekauft, hätte er auch dreimal so viel bezahlt: $3 \cdot \text{I:}\; 6a + 6b = 30$.

Wie du eine einzelne Gleichung umformst, steht in [[Äquivalenzumformung]].

### Typischer Fehler

> [!failure]- Häufiger Fehler
> $$
> 3 \cdot \text{I:}\quad 6a + 6b = 10
> $$
> Das stimmt nicht, weil die rechte Seite nicht mit 3 multipliziert wurde. Dreimal so viel Obst kostet auch dreimal so viel Geld.
>
>> [!success] So stimmt es
>> $$
>> 3 \cdot \text{I:}\quad 6a + 6b = 30
>> $$

### Check dich

- Erklär mit eigenen Worten, warum eine Gleichung mit zwei Unbekannten unendlich viele Lösungen hat.
- Denk dir einen eigenen Einkauf mit zwei Personen aus und rechne die Preise aus.
- Warum darfst du eine Gleichung nicht mit 0 multiplizieren? (Tipp: Was bleibt dann von Papas Einkauf übrig?)

### Wie geht es weiter?

Mit drei Unbekannten (zum Beispiel noch Kiwis dazu) brauchst du drei Gleichungen, und das Rechnen wird schnell unübersichtlich. Dafür gibt es ein festes Rezept: das [[Gauß-Verfahren]].

Aufgaben zum Üben: [[LGS Übungen]]



<iframe src="https://learningapps.org/watch?app=5100189" style="border:0px;width:100%;height:500px" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"></iframe>








<div style="font-size:0.85em; color:var(--text-muted); margin-top:2em; border-top:1px solid var(--background-modifier-border); padding-top:0.5em;">
  Inhalt teilweise übernommen von:  
  <a href="https://www.schule-bw.de" target="_blank" rel="noopener noreferrer">schule-bw.de</a>, lizenziert unter <a href="https://creativecommons.org/licenses/by/4.0/" target="_blank" rel="noopener noreferrer">CC BY 4.0</a>.<br>
  Änderungen vorgenommen.
</div>

