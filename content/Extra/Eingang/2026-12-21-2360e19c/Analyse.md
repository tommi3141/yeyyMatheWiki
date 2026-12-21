---
eingang: 2026-12-21
status: analysiert
anweisung: Sprachnachricht – zum Thema Transformation von Funktionen kommt ein eigenes GeoGebra-File, in dem man alle Transformationen selbst ausprobieren kann; Stil ähnlich wie bei Scheitelform oder Histogramm.
thema: Transformation von Funktionen (Verschieben, Strecken, Spiegeln)
stufe: Oberstufe
themenbereich: Analysis
notiztyp: Erklärung
entscheidung: neu
ziel: Oberstufe/Transformation von Funktionen.md
draft: true
---

%%
Analyse zur Sprachnachricht vom 2026-12-21. Kein Foto, kein Text.
%%

## Transkription

Kein Foto. Sinngemäß aus der Sprachnachricht:

- Der Inhaber erstellt zum Thema **Transformation von Funktionen** ein eigenes GeoGebra-File.
- Darin sollen sich **alle Transformationen** selbst ausprobieren lassen.
- Der Stil soll ähnlich sein wie bei der **Scheitelform** (`GeoGebra/scheitelform.ggb`) bzw. beim
  **Histogramm** (`GeoGebra/histogramm.ggb`).

Die `.ggb`-Datei liegt noch nicht im Vault. Der Entwurf bereitet die Notiz vor, in die das Applet kommt.

## Einordnung

- **Thema und Stufe:** Verschieben, Strecken und Spiegeln beliebiger Funktionen über
  $g(x) = a \cdot f(b(x - c)) + d$. In der [[Checklist Abi]] steht es als „Funktionen manipulieren",
  deshalb Oberstufe. Gleiche Parameterbenennung wie in [[Funktionsterm aufstellen]] (Sinus).
- **Vorgeschlagene Tags:** Oberstufe, Analysis, Erklärung, GeoGebra
- **Ordner:** Oberstufe

## Dedupe

| Vorhandene Notiz | Überschneidung | Entscheidung |
|---|---|---|
| [[Funktionsterm aufstellen]] | Parameter $a, b, c, d$ nur für die Sinusfunktion, fremdes Applet (iframe geogebra.org), kaum Text | verweisen (nicht geändert, weil veröffentlicht) |
| [[Scheitelform]] | Spezialfall $f(x) = x^2$ ohne $b$, Stil-Vorbild für Notiz und Applet | verweisen |
| [[Histogramm]] | nur Stil-Vorbild für das Applet | ignorieren |
| [[Checklist Abi]] | Zeile „Funktionen manipulieren" verweist bisher auf [[Funktionsterm aufstellen]] | verweisen, Änderung als Rückfrage |
| [[GeoGebra]] | Liste „Applets auf dieser Website" | ergänzen (eine Zeile, Notiz ist selbst Entwurf) |

## Vorschlag für das Applet (nur Idee, Entscheidung beim Inhaber)

Abgeleitet aus dem Notiztext, damit Applet und Fragen zusammenpassen:

- Regler $a$, $b$, $c$, $d$ (mit $a \neq 0$, $b \neq 0$), Funktion $g(x) = a \cdot f(b(x - c)) + d$.
- Ausgangsfunktion $f$ wählbar (z. B. $x^2$, $x^3$, $\sqrt{x}$, $\sin(x)$) und gestrichelt dargestellt.
- Für die Textspalte von ca. 620 px entwerfen, Einbettung wie bei der Scheitelform mit `|860x620`.

## Unsicherheiten und Rückfragen

- Dateiname der `.ggb`-Datei ist geraten (`transformation-von-funktionen.ggb`). Embed steht deshalb
  noch im Kommentar `%% … %%`.
- Ob das Applet wirklich vier Regler, eine wählbare Ausgangsfunktion und eine gestrichelte
  Vergleichskurve hat, ist nicht bekannt. Der Text unter „Probier es selbst" geht davon aus.
