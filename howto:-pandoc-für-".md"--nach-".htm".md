## pandoc template

## Name / Ort

+ Name: pandoc_template.html5
+ Im Ordner: /development

## Inhalt

Sie enthält die vom Standard abweichenden und erweiterten css Formatierungen, die in den Header der HTML-Dateien geschrieben werden und den Erweiterungen des Firefoxmoduls "Markdown Viewer Webext" entsprechen.

## Verwendung

Der Aufruf zur Erzeugung der .htm-Dateien lautet:  
pandoc -s --template=/<Pfad_zu>/development/pandoc_template.html5 --metadata title="<Titel_der_Handbuchseite>" --toc -o /<Pfad_zu>/data/de/<Dateiname>_de.htm /<Pfad_zu>/data/de/<Dateiname>_de.md

### Titel und Überschrift 1. Ordnung (#)

Der Titel, der später im .htm erscheint **muss in der ersten Zeile der .md-Datei stehen**.  
Die Notation lautet:

% \<Mein Titel\>

Er ersetzt die bisherigen Überschriften 1. Ordnung (eine #).

### Überschriften 2., 3., 4. Ordnung (##, ###, ####)

Die Überschriften der 1. bis 3. Ordnung werden für das automatisch erstellte Inhaltsverzeichnis ausgewertet. Da im Text keine Überschrift 1. Ordnung verwendet werden soll, hat das Inhaltsverzeichnis nur zwei Ebenen und wird dadurch nicht übermäßig groß.

Für ein gutes Layout vor den Überschriften 2. Ordnung bitte eine horizontale Linie einfügen. Das sieht im Quelltext so aus:

~~~
Text des vorhergehenden Absatzes ist hier zu Ende.
  (Leerzeile)
---
  (Leerzeile)
## Überschrift 2. Ordnung
~~~
