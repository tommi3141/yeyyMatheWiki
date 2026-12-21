---
foto:
  - foto-1.jpg
  - foto-2.jpg
eingang: 2026-12-21
status: analysiert
anweisung: Kein Text. Sprachnachricht fasst die Stunde zu Transformationen von Funktionsgraphen zusammen (Verschieben nach oben/unten und rechts/links, Strecken in y- und x-Richtung, Spiegelung an der x-Achse).
thema: Transformation von Funktionsgraphen
stufe: Oberstufe
themenbereich: Analysis
notiztyp: Erklärung
entscheidung: neu
ziel: Oberstufe/Transformation von Funktionsgraphen.md
draft: true
---

%%
Analyse zu zwei Tafelfotos und einer Sprachnachricht. Auf den Fotos stehen keine Namen und keine Anweisungen.
Zusätzlich angelegt: Oberstufe/Transformation von Funktionsgraphen Übungen.md
%%

## Transkription

### foto-1.jpg (Tafel, Hochformat)

- Eingerahmt: $f(x) = \sqrt{x}$
- Mengendiagramm: links Menge „x“ mit $0$ und $4$, Pfeile in einen Kasten „$f(x)$“, von dort Pfeile in eine Menge „y“ mit $0$ und $2$.
- Rechts oben: $g(x) = -\frac{1}{2} f(x) = -\frac{1}{2} x^3$ (hier ist offenbar $f(x) = x^3$ gemeint, nicht $\sqrt{x}$)
- $g(x) = f(x) - 2 = \sqrt{x} - 2$
- $g(x) = f(x-3)$
- Wertetabelle:

| $x$ | 0 | 1 (eingekreist) | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| $f(x)$ | 0 | 1 | 1,4… | 1,73 | 2 | 2,… | [unleserlich/leer] | | | 3 |
| $g(x) = \sqrt{x-1}$ | ✗ | 0 | 1 | 1,4 | 1,73 | 2 | | | | |
| $h(x) = \sqrt{x} + 1$ | 1 | 2 | 2,4 | 2,73 | 3 | 3,… | | | | |
| $i(x) = 2\cdot\sqrt{x}$ | 0 | 2 | 2,8 | 3,46 | 4 | 4,… | | | | |

  Schräge Pfeile von $f(0)=0$ zu $g(1)=0$ und von $f(1)=1$ zu $g(2)=1$.
- Unter der Tabelle: $i(x) = 2 \cdot f(x)$, darunter ein einzelnes „x“ [Bedeutung unklar].

### foto-2.jpg (Tafel, Querformat)

Überschrift: **Transformationen von Funktionsgraphen**

1. **Verschieben nach oben/unten:** Graph von $f(x)$, darüber gestrichelt $h(x) = f(x) + 1 = \sqrt{x} + 1$, Pfeile der Länge 1 nach oben.
2. **Verschieben nach rechts/links** („links“ durchgestrichen bzw. verwischt): $f(x) = \sqrt{x}$ und $g(x) = f(x-1) = \sqrt{x-1}$, Startpunkt wandert von $0$ nach $1$.
3. **Strecken/stauchen in y-Richtung:** $i(x) = 2 \cdot f(x) = 2\sqrt{x}$ (die 2 eingekreist), $-3 \cdot f(4) = -3 \cdot \sqrt{4} = -6$, Kasten: „$-f(x)$ → Spiegelung an x-Achse“.
4. **Strecken in x-Richtung:** Graph mit Rechteck bis $x = 4$ bzw. $x = 8$, daneben $f(-x)$ (ohne Erklärung), $j(x) = \sqrt{\phantom{x}}$ [Inhalt der Wurzel weggewischt], $j(2) = 1$, $j(8) = 2$, $j(4) = 1{,}4$, $f(3) = 1{,}73$ (eingekreist), $j(8) = 2$, $j(6) = 1{,}73$, unten: $j(x) = f(\frac{1}{2}x) = \sqrt{\frac{x}{2}}$.
   Am linken Rand ein kleines „4“ bei der Achse des ersten Diagramms [Bedeutung unklar].

### Sprachnachricht (sinngemäß)

Thema der Stunde: Transformation von Funktionsgraphen. Verschieben nach oben: $h(x) = f(x) + 1$, in der Wertetabelle wird zu jedem Wert 1 addiert. Verschieben nach rechts: $g(x) = f(x-1)$; um den alten Funktionswert an der Stelle 0 zu bekommen, muss man jetzt $x = 1$ einsetzen, deshalb wandert alles um 1 nach rechts. Streckung in y-Richtung: Faktor $a$ vor $f(x)$, jeder y-Wert wird z. B. verdoppelt; $a < 0$ spiegelt an der x-Achse, $\lvert a \rvert < 1$ staucht. Streckung in x-Richtung: laut Transkript „$j(x) = f(1{,}5x)$“, alles wird entlang der x-Achse um den Faktor 2 gestreckt; Beispiel $f(3) = 1{,}73$ und $j(6) = 1{,}73$.

## Einordnung

- **Thema und Stufe:** Transformationen (Verschieben, Strecken, Spiegeln) allgemeiner Funktionen am Beispiel $f(x) = \sqrt{x}$. Steht in [[Checklist Abi]] unter „Funktionen manipulieren“, daher Oberstufe (Einführungsphase).
- **Vorgeschlagene Tags:** Oberstufe, Analysis, Erklärung (Übungs-Notiz: Aufgaben)
- **Ordner:** Oberstufe

## Dedupe

| Vorhandene Notiz | Überschneidung | Entscheidung |
|---|---|---|
| [[Funktionsterm aufstellen]] | Parameter $a, b, c, d$ nur für die Sinusfunktion, kurzer Text plus Applet | verweisen |
| [[Scheitelform]] | Verschieben und Strecken nur für Parabeln | verweisen |
| [[Wurzeln]] | Grundlagen zu Wurzeln, Beispielfunktion $\sqrt{x}$ | verweisen |
| [[Was ist eine Funktion]] | Funktion als Zuordnung (Mengendiagramm auf foto-1) | verweisen |
| [[Checklist Abi]] | Punkt „Verschieben, Strecken und Spiegeln“ verlinkt auf [[Funktionsterm aufstellen]] | nicht geändert, Rückfrage |

## Unsicherheiten und Rückfragen

- Sprachnachricht sagt „$f(1{,}5x)$“, die Tafel zeigt $j(x) = f(\frac{1}{2}x)$. Nur $\frac{1}{2}$ passt zu „Faktor 2“ und zu $j(6) = f(3) = 1{,}73$. Wahrscheinlich ein Hörfehler („einhalb“ statt „1,5“). Übernommen: $f(\frac{1}{2}x)$.
- Auf foto-1 steht $g(x) = -\frac{1}{2} f(x) = -\frac{1}{2}x^3$, also mit einem anderen $f$ ($f(x) = x^3$). Im Entwurf als eigenes Beispiel mit $f(x) = x^3$ gekennzeichnet.
- $f(-x)$ (Spiegelung an der y-Achse) steht auf foto-2, wird aber weder an der Tafel noch in der Sprachnachricht erklärt. Im Entwurf kurz ergänzt, bitte prüfen.
- Alle Tafelwerte nachgerechnet: Tabelle, $-3\cdot f(4) = -6$, $j(2)=1$, $j(4)=\sqrt{2}\approx 1{,}41$, $j(6)=\sqrt{3}\approx 1{,}73$, $j(8)=2$ sind korrekt. Kein Rechenfehler gefunden.
