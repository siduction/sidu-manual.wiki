## Einleitung
Am Anfang der neu erstellten Markdown-Dateien befindet sich im "INFOBEREICH FÜR DIE AUTOREN" ein Vermerk mit dem RC-Status.  
Mein Vorschlag: Wir verwenden die Stufen RC1 - RC3.

## RC Definition
* **RC1:**
    * Inhalte aktualisiert, veraltete entfernt, neue hinzugefügt, Reihenfolge ggf. angepasst.
    * Externe Links geprüft und aktualisiert.
    * Interne Links auf "datei_de.md" aktualisiert (keine Verwendung von "\_OLD\_" oder "\_WIP\_"). Das ist zum testen wichtig. Sie werden bei der Veröffentlichung mittels Script auf ".html" umgestellt.
    * Layout bearbeiten. Überschriftenhirarchie, Verwendung der drei inline span-Bereiche, Inhaltsverzeichnis, Listen, Tabellen, horizontale Linien z. B. um Kapitel abzutrennen.
* **RC2:**  
Der Status wird erreicht wenn die nachfolgenden Punkte erfolgreich durchlaufen wurden. Bei Verbesserungsbedarf im "INFOBEREICH FÜR DIE AUTOREN" einen entsprechenden Vermerk mit Datum eintragen und in RC1 belassen.
    * Inhalte durch eine sachkundige Person prüfen.
    * Rechtschreibprüfung.
    * Layout prüfen.
* **RC3:**  
Dies ist der unmittelbare Veröffentlichungskandidat. Fehler entweder sofort berichtigen, oder bei umfangreicheren Arbeiten mit entsprechendem Vermerk nach RC1 zurückstufen.
    * Inhalte durch eine zweite, sachkundige Person prüfen.
    * Abschließend Layout, Rechtschreibung und alle Links prüfen.

## Sonstiges  
Der spezielle CSS-Code für die Warnungen, code- und span-Bereiche ist auf github nicht verfügbar. Der Test des Layout sollte daher lokal auf dem eigenen PC mit den im readme beschriebenen Einstellungen erfolgen. 

## 2021-02-08 
Für die Erstellung der html-Dateien benutze ich pandoc mit dem template  
https://github.com/siduction/sidu-manual/tree/WIP/development/pandoc_template.html5  
Befehl wie folgt auf dem eigenen PC im Ordner "/de"  
pandoc -s --template=/\<your-folder\>/development/pandoc_template.html5 --toc -o ./welcome_de.htm ./welcome_de.md