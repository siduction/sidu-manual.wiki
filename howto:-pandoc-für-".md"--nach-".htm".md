## pandoc template

## Name / Ort

+ Name: pandoc_template.html5
+ Im Ordner: /development

## Inhalt

Sie enthält die vom Standard abweichenden und erweiterten css Formatierungen, die in den Header der HTML-Dateien geschrieben werden und den Erweiterungen des Firefoxmoduls "Markdown Viewer Webext" entsprechen.

## Verwendung

Der Aufruf zur Erzeugung der .htm-Dateien lautet:  
pandoc -s --template=/<Pfad_zu>/development/pandoc_template.html5 --metadata title="<Titel_der_Handbuchseite>" --toc -o /<Pfad_zu>/data/de/<Dateiname>_de.htm /<Pfad_zu>/data/de/<Dateiname>_de.md

### Titel

-- wird noch fortgesetzt --