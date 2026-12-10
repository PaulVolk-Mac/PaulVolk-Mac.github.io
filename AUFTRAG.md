# Auftrag: User-Seite auf die WordCaps-2-Verkaufsseite

## Ziel

Wer https://paulvolk-mac.github.io/ öffnet, kommt auf die aktuelle Verkaufsseite von WordCaps 2. Dort steht, was die App macht, und der Kauf-Button geht zu Gumroad.

## Quelle / Dateien

- `index.html`: Titel „WordCaps Studio“, Canonical und Meta-Refresh zeigen auf https://paulvolk-mac.github.io/wordcaps/. Der sichtbare Link ebenfalls.
- Zieladresse, schon live: https://wordcaps.onkeljaulana.com/
- Kauf, schon auf dieser Zielseite, nicht hier duplizieren: https://volkster45.gumroad.com/l/ofhrrc

`robots.txt` nicht anfassen, außer der einzige Sitemap-Hinweis würde nach der Änderung ins Leere zeigen. Wenn ja, den Eintrag auf die Zielseite setzen oder entfernen und das im PR begründen.

## Zwei Wege

1. Empfohlen: `index.html` bleibt eine kurze Weiterleitung. Refresh, Canonical und der eine sichtbare Link zeigen auf https://wordcaps.onkeljaulana.com/. Der Satz auf der Seite bleibt sachlich: WordCaps 2 setzt Wort-für-Wort-Untertitel offline unter Windows.
2. Alternative, nicht bauen: auf dieser User-Seite einen Termin-Dienst für Trainer anbieten (ein Reel einschicken, untertiteltes Video zurück). Dafür gibt es keinen Preis und keinen Ablauf. Die Weiterleitung bringt Besucher auf die Seite, die schon verkauft.

## Grenzen

- Keinen zweiten Shop, keine Sterne, keine Kundenstimmen, keine neuen Preise auf dieser Seite.
- Die Gumroad-URL nicht hier einbauen. Der Kauf bleibt auf wordcaps.onkeljaulana.com.
- Nicht deployen. Nicht auf `main` pushen. Diesen PR nicht selbst mergen. Ein Merge würde über GitHub Pages live gehen; das entscheidet der Review.
- Vor dem Ändern prüfen, dass https://wordcaps.onkeljaulana.com/ mit HTTP 200 antwortet. Wenn nicht, nichts umbiegen und den Statuscode im PR nennen.

## Schritte

1. `curl -sI https://wordcaps.onkeljaulana.com/` und den Status notieren.
2. Nur bei 200: in `index.html` Canonical, Refresh und den sichtbaren Link auf https://wordcaps.onkeljaulana.com/ setzen. „WordCaps Studio“ und `paulvolk-mac.github.io/wordcaps` entfernen.
3. Den Testbefehl ausführen.

## Erfolgskriterium

`index.html` enthält `https://wordcaps.onkeljaulana.com/` als Refresh-Ziel und als einzigen Link. Die Zeichenfolge `paulvolk-mac.github.io/wordcaps` kommt nicht mehr vor. Der Seitentitel nennt WordCaps 2.

## Testbefehl

```bash
python3 -c "import pathlib; t=pathlib.Path('index.html').read_text(); assert 'https://wordcaps.onkeljaulana.com/' in t; assert 'paulvolk-mac.github.io/wordcaps' not in t; assert 'WordCaps 2' in t; print('ok')"
```
