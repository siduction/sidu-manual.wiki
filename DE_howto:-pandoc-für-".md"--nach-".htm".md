## pandoc template

## Name / Ort

+ Name: pandoc_template.html5
+ Im Ordner: /development

## Inhalt

Sie enthält die vom Standard abweichenden und erweiterten css Formatierungen, die in den Header der HTML-Dateien geschrieben werden und den Erweiterungen des Firefoxmoduls "Markdown Viewer Webext" entsprechen.

## Verwendung

Der Aufruf zur Erzeugung der .htm-Dateien lautet (in einer Zeile):  
pandoc -s --template=/<Pfad_zu>/development/pandoc_template.html5 --toc --toc-depth=4 -o /<Pfad_zu>/data/de/<Dateiname>_de.htm /<Pfad_zu>/data/de/<Dateiname>_de.md

### Titel und Überschrift 1. Ordnung (#)

Der Titel, der später im .htm erscheint **muss in der ersten Zeile der .md-Datei stehen**.  
Die Notation lautet:

% \<Mein Titel\>

Er ersetzt die bisherigen Überschriften 1. Ordnung (eine #).

### Überschriften 2., 3., 4. Ordnung (##, ###, ####)

In den .md-Dateien verwenden wir nur Überschriften 2. bis 4. Ordnung.  
Die Überschriften bis zur 4. Ordnung werden für das automatisch erstellte Inhaltsverzeichnis ausgewertet. 

~~Für ein gutes Layout vor den Überschriften 2. Ordnung bitte eine horizontale Linie einfügen. Das sieht im Quelltext so aus:~~