---
foto: foto-1.jpg
eingang: 2026-12-08
status: analysiert
anweisung: "(kein Text) Sprachnachricht: Bernoulli-Formel am Beispiel eines Glücksrads mit Gewinnwahrscheinlichkeit 1/4, 50-mal gedreht. Erst Intuition, welche Trefferzahl am wahrscheinlichsten ist, dann Histogramm der Verteilung, mit dem vorhandenen GeoGebra-Applet der Website verbinden."
thema: Bernoulli-Formel und Binomialverteilung (Glücksrad, n = 50, p = 1/4)
stufe: Oberstufe
themenbereich: Stochastik
notiztyp: Erklärung
entscheidung: neu
ziel: Oberstufe/Bernoulli-Formel.md
draft: true
---

%%
Analyse-Sidecar zu foto-1.jpg (Tafelbild). Keine Personen oder Namen auf dem Foto.
%%

## Transkription

Tafelbild, von links nach rechts.

**Links: Histogramm (Handskizze)**

- y-Achse beschriftet mit $P(X=k)$, Markierungen: $12{,}94\,\%$, $11{,}94$ und eine kleine Marke weiter unten: [unleserlich, „2,5 %“ oder „2 %“].
- x-Achse beschriftet mit $k$, Marken: $7,\ 8,\ 9,\ 10,\ 11,\ 12,\ 13,\ 14,\ 25,\ 50$.
- Balken etwa von $k=6$ bis $k=14$, höchster Balken bei $k=12$ (gestrichelt auf $12{,}94\,\%$), Balken bei $k=11$ auf $11{,}94\,\%$. Rechts davon eine gestrichelte Kurve, die bis $k=50$ fast auf null ausläuft.
- Oben über dem Histogramm ein angefangenes „$P($“ ohne Fortsetzung.

**Mitte und rechts: Rechnungen**

- Eingerahmt: $P(X=11) = 11{,}94\,\%$
- $P(B) = P(X \le 11) = P(X=11) + P(X=10) + \ldots + P(X=1) + P(X=0) = \underline{38{,}2\,\%}$
- Unter $P(X\le 11)$ mit geschweifter Klammer: „kumulierte Wahrsch.“, darunter $n = 50$, $k \le 11$, $p = \frac14$
- $P(X \le 9)$ (allein stehend)
- $P(X \le 50) = 100\,\%$
- $P(X \le 13) \approx 50\,\%$
- Eingerahmt: $P(X \ge 10) = 1 - P(X \le 9)$
- $P(X > 9) = P(X \ge 10)$

Was das Ereignis $B$ ist, steht nicht auf dem Foto (aus der Rechnung: „höchstens 11 Treffer“).

## Nachrechnung

$X \sim B(50;\ 0{,}25)$, Rekursion $P(X=k+1) = P(X=k)\cdot\frac{50-k}{k+1}\cdot\frac13$, Start $P(X=0)=0{,}75^{50}\approx 5{,}66\cdot10^{-7}$.

| $k$ | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|
| $P(X=k)$ | 7,21 % | 9,85 % | 11,94 % | 12,94 % | 12,61 % | 11,11 % |

- $P(X=11)\approx 11{,}94\,\%$ ✔, $P(X=12)\approx 12{,}94\,\%$ ✔ (Maximum, Kontrolle: $\binom{50}{12}\cdot0{,}25^{12}\cdot0{,}75^{38}\approx0{,}1294$)
- $P(X\le 11)\approx 0{,}3816 \approx 38{,}2\,\%$ ✔
- $P(X\le 9)\approx 16{,}37\,\%$, also $P(X\ge 10)\approx 83{,}63\,\%$
- **$P(X\le 13)\approx 50\,\%$ stimmt nicht:** $P(X\le 12)\approx 51{,}1\,\%$, $P(X\le 13)\approx 63{,}7\,\%$. Die 50-%-Grenze wird schon bei $k=12$ überschritten. In der Notiz korrigiert.
- $P(X\le 50)=100\,\%$ ✔, Komplementregel und $P(X>9)=P(X\ge10)$ ✔
- Erwartungswert $\mu = 50\cdot\frac14 = 12{,}5$, wahrscheinlichster Wert $12$.

## Einordnung

- **Thema und Stufe:** Bernoulli-Kette, Bernoulli-Formel, kumulierte Wahrscheinlichkeit, Histogramm der Binomialverteilung. Abi-Stoff Stochastik („Bernoulli-Formel“ steht in der Checklist Abi).
- **Vorgeschlagene Tags:** Oberstufe, Stochastik, Erklärung
- **Ordner:** Oberstufe

## Dedupe

| Vorhandene Notiz | Überschneidung | Entscheidung |
|---|---|---|
| [[Histogramm]] | GeoGebra-Applet zur Binomialverteilung (iframe, bis $n=200$) mit Ableseaufgaben; keine Bernoulli-Formel, kein Glücksrad | verweisen (das ist das „GeoGebra-Skript auf der Homepage“); nicht geändert, weil veröffentlicht (`draft: false`) |
| [[Checklist Abi]] | Zeile „Binomialverteilung: Bernoulli-Experiment / Bernoulli-Kette / Bernoulli-Formel“ | verweisen |
| [[Oberstufe/index\|Oberstufe]] | Stochastik-Abschnitt listet nur Histogramm | ergänzen (ein Listenpunkt, Notiz ist selbst Draft) |

Suche nach „Bernoulli“, „Binomial“, „Glücksrad“, „kumuliert“: keine eigene Notiz zum Thema vorhanden.

## Unsicherheiten und Rückfragen

- Tafel: $P(X\le13)\approx50\,\%$ ist falsch, richtig ist $P(X\le12)\approx51{,}1\,\%$ bzw. $P(X\le13)\approx63{,}7\,\%$.
- Marke unten an der y-Achse unleserlich (vermutlich ca. 2–2,5 % bei $k=7$; tatsächlich $P(X=7)\approx2{,}6\,\%$).
- Ereignis $B$ ist auf dem Foto nicht definiert; in der Notiz als „höchstens 11-mal gewinnen“ formuliert.
- Sprachnachricht sagt „Bernoulli-Gleichung“, gemeint ist vermutlich die Bernoulli-Formel.
