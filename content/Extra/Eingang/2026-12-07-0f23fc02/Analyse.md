---
foto:
  - foto-1.jpg
  - foto-2.jpg
eingang: 2026-12-07
status: analysiert
anweisung: "Kein Text, nur Sprachnachricht. Sinngemäß: Mindestens zwei Seiten zu linearen Gleichungssystemen. Seite 1: Woher kommen LGS? Einstieg über Foto 1 (Ecke links oben), Äpfel-Bananen-Beispiel: Papa kauft 2 Äpfel und 2 Bananen für 10 €, das hat unendlich viele Lösungen (Beispiel zeigen). Eindeutig wird es erst mit einer zweiten Gleichung: Mama kauft 1 Apfel und 2 Bananen für 8 €. Vergleich: ein Apfel weniger, 2 € weniger, also kostet ein Apfel 2 €. Seite 2: Gauß-Verfahren, erst ausgeschrieben mit x1, x2, x3, dann zeigen, dass die Matrixschreibweise Schreibarbeit spart. Die Aufgabe von Foto 2 stammt aus einem Buch und soll abgeändert werden (Lösung selbst erstellt). Dazu ähnliche Übungsaufgaben."
thema: Lineare Gleichungssysteme (Einstieg) und Gauß-Verfahren
stufe: Oberstufe
themenbereich: Algebra
notiztyp: Erklärung
entscheidung: "ergänzen (Oberstufe/LGS.md), neu (Oberstufe/Gauß-Verfahren.md, Oberstufe/LGS Übungen.md)"
ziel: "Oberstufe/LGS.md, Oberstufe/Gauß-Verfahren.md, Oberstufe/LGS Übungen.md"
draft: true
---

%%
Analyse zu zwei Tafelfotos und einer Sprachnachricht. Auf den Fotos stehen keine Namen und keine Anweisungen an die Pipeline.
%%

## Transkription

### Foto 1 (Tafel „LGS“)

Überschrift: **LGS (lineare Gleichungs-Systeme)**

Links oben (Äpfel-Bananen-Beispiel):

$$
\begin{aligned}
\text{I:}\quad 2a + 2b &= 10 \\
\text{II:}\quad a + 2b &= 8
\end{aligned}
$$

Zwischen I und II eine Nebenrechnung: unter $2a$ eine Klammer mit „4“, daneben $4 + 2b = 10 \;\; |-4$ (also $a = 2$ eingesetzt).

Unter dem Strich:

$$
\begin{aligned}
\text{I} - \text{II:}\quad a + 0 &= 2 \\
\text{I} + \text{II:}\quad 3a + 4b &= 18
\end{aligned}
$$

Darunter eine leere Matrix-Klammer mit senkrechtem Strich (nicht ausgefüllt). Ein Pfeil „I · 3“ führt von Zeile I nach unten zu

$$
6a + 6b = 30
$$

Rechts, „Regeln:“

1. Wir dürfen Zeilen addieren/subtrahieren ($\oplus$ / $\ominus$)
2. Wir dürfen Zeilen vertauschen
3. Zeilen mit einer Zahl mult./div. ($\odot$ / $\oslash$)

Rechts unten ein Bruchstück einer anderen Rechnung (Matrix, nur teilweise beschriftet, links davon „II“):

$$
\left(\begin{array}{ccc|c} \text{[leer]} & & & \\ 0 & 4 & \text{[leer]} & \text{[leer]} \\ 0 & 0 & 3 & 9 \end{array}\right) \Rightarrow 3x_3 = 9, \quad \boxed{x_3 = 3}
$$

### Foto 2 (Tafel „Gauß-Algorithmus“)

Ganz links oben eine sehr blasse Notiz: [unleserlich, evtl. „T(x=1)“].

Oben neben der Überschrift Nebenrechnungen zu Vorzeichen: $2-3=-1$, $\;2\cdot 2 - (-2)$, $\;1 - -2 = 1+2 =$ [nicht zu Ende geschrieben].

**Linke Spalte, ausgeschrieben:**

$$
\begin{aligned}
\text{I:}\quad 4x_1 + 3x_2 + 2x_3 &= 2 \\
\text{II:}\quad -x_1 + x_2 + 3x_3 &= -4 \\
\text{III:}\quad x_1 + 2x_2 + 2x_3 &= -3
\end{aligned}
$$

Nach „II + III“:

$$
\begin{aligned}
\text{I:}\quad 4x_1 + 3x_2 + 2x_3 &= 2 \\
\text{II:}\quad 3x_2 + 5x_3 &= -7 \\
\text{III:}\quad x_1 + 2x_2 + 2x_3 &= -3 \qquad 4\,\text{III} - \text{I}
\end{aligned}
$$

(mit eingezeichneter Treppe), danach:

$$
\begin{aligned}
\text{I:}\quad 4x_1 + 3x_2 + 2x_3 &= 2 \\
\text{II:}\quad 3x_2 + 5x_3 &= -7 \\
\text{III:}\quad 5x_2 + 6x_3 &= -14
\end{aligned}
$$

**Mittlere Spalte, dasselbe als Matrix:**

$$
\left(\begin{array}{ccc|c} 4 & 3 & 2 & 2 \\ -1 & 1 & 3 & -4 \\ 1 & 2 & 2 & -3 \end{array}\right)
\;\to\;
\left(\begin{array}{ccc|c} 4 & 3 & 2 & 2 \\ 0 & 3 & 5 & -7 \\ 1 & 0 & 2 & -3 \end{array}\right)
\;\to\;
\left(\begin{array}{ccc|c} 4 & 3 & 2 & 2 \\ 0 & 3 & 5 & -7 \\ 0 & 5 & 6 & -14 \end{array}\right)
$$

Bei der dritten Matrix stehen links „5 · II“ und „3 · III“. Zwischen zweiter und dritter Matrix ein Zahlenstrahl mit 0, 1, 2 (Nebenerklärung, vermutlich zu Vorzeichen).

**Rechte Spalte:**

$$
\begin{aligned}
\text{I:}\quad 4x_1 + 3x_2 + 2x_3 &= 2 \\
\text{II:}\quad 15x_2 + 25x_3 &= -35 \qquad :5\ \text{[so auf der Tafel]} \\
\text{III:}\quad 15x_2 + 18x_3 &= -42 \qquad \text{II} - \text{III}
\end{aligned}
$$

Stufenform:

$$
\begin{aligned}
\text{I:}\quad 4x_1 + 3x_2 + 2x_3 &= 2 \\
\text{II:}\quad 3x_2 + 5x_3 &= -7 \\
\text{III:}\quad 7x_3 &= 7
\end{aligned}
$$

Rückwärts einsetzen: aus III $7x_3 = 7 \;|:7 \Rightarrow \boxed{x_3 = 1}$; in II: $3x_2 + 5 = -7 \;|-5$, $3x_2 = -12 \;|:3 \Rightarrow \boxed{x_2 = -4}$; in I: $4x_1 + 3\cdot(-4) + 2\cdot 1 = 2$, $4x_1 - 12 + 2 = 2$, $4x_1 = 12 \Rightarrow \boxed{x_1 = 3}$. Ergebnis: $(3, -4, 1)$.

## Nachgerechnet

- **Foto 1:** $a = 2$, $b = 3$. Probe: $2\cdot 2 + 2\cdot 3 = 10$ ✓, $2 + 2\cdot 3 = 8$ ✓. Auch $\text{I}+\text{II}$: $3a + 4b = 18$ ✓ und $3\cdot\text{I}$: $6a + 6b = 30$ ✓.
- **Foto 2:** Alle Umformungen stimmen. Probe mit $(3, -4, 1)$: I $12 - 12 + 2 = 2$ ✓, II $-3 - 4 + 3 = -4$ ✓, III $3 - 8 + 2 = -3$ ✓.
- **Fehler auf Foto 2:** In der zweiten Matrix der mittleren Spalte steht als dritte Zeile $1\;\,0\;\,2 \mid -3$. Richtig wäre $1\;\,2\;\,2 \mid -3$ (Zeile III wurde in diesem Schritt nicht verändert). Die nächste Matrix ($0\;\,5\;\,6 \mid -14$) passt wieder zur richtigen Zeile.
- Die Notiz „:5“ neben $15x_2 + 25x_3 = -35$ passt nicht zum Rechenweg (dort wurde mit 5 multipliziert, nicht geteilt). Vermutlich ein Hinweis, dass man die Zeile durch 5 zurückteilen kann. Unklar.

## Einordnung

- **Thema und Stufe:** Lineare Gleichungssysteme mit 2 Unbekannten (Einstieg, Additionsverfahren) und mit 3 Unbekannten (Gauß-Verfahren, Matrixschreibweise). Gauß mit 3×3 ist Oberstufe (steht in [[Checklist Abi]] unter „LGS lösen“). Die vorhandene Notiz `LGS.md` liegt ebenfalls in `Oberstufe/`.
- **Vorgeschlagene Tags:** Oberstufe, Algebra, Erklärung (Übungsnotiz: Oberstufe, Algebra, Aufgaben)
- **Ordner:** Oberstufe

## Dedupe

| Vorhandene Notiz | Überschneidung | Entscheidung |
|---|---|---|
| [[LGS]] | Stichpunkt-Skizze zu genau diesem Einstieg (Äpfel/Bananen, unendlich viele Lösungen, Regeln, „Gauss Verfahren“ leer) | ergänzen: ausgearbeiteter Einstieg unten angefügt, bestehender Text unverändert |
| [[Checklist Abi]] | Zeile „LGS lösen: Einsetzungsverfahren, Gaußverfahren“ | ignorieren (Checkliste nicht verändert, Verlinkung entscheidet der Inhaber) |
| [[Äquivalenzumformung]] | Umformen einzelner Gleichungen | verweisen |
| [[Gleichungen]] | nur Todo-Skelett | ignorieren |
| — | Keine Notiz zum Gauß-Verfahren, keine Übungsnotiz zu LGS | neu: [[Gauß-Verfahren]], [[LGS Übungen]] |

## Unsicherheiten und Rückfragen

- Die bestehende `LGS.md` nutzt im Äpfel-Bananen-Beispiel andere Zahlen ($2a + 2b = 6$, $a + 2b = 5$) als Tafel und Sprachnachricht ($10$ € und $8$ €). Der neue Abschnitt nutzt 10 €/8 €. Außerdem steht dort „(a = und b= 1)“: Für die alten Zahlen wäre $a = 1$, $b = 2$ richtig. Bestehender Text wurde nicht verändert.
- Die Gauß-Aufgabe von Foto 2 stammt laut Inhaber aus einem Buch. Im Wiki steht deshalb ein selbst ausgedachtes System mit anderer Lösung; die Buchaufgabe wurde nicht übernommen.
- Fehler in der Matrix auf Foto 2 (dritte Zeile $1\;0\;2$ statt $1\;2\;2$) und die unklare Notiz „:5“, siehe oben.
- Der Wunsch nach „mindestens zwei Seiten“ wurde als Ergänzung von `LGS.md` (Seite 1) und neue Notiz `Gauß-Verfahren.md` (Seite 2) umgesetzt.
