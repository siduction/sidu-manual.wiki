## Was ist aufgefallen, wie zu ändern, wer macht es?

### Aufgefallen

+ **hd-install-crypt_de.md**  
    Status: OLD  
    wegen mangelnder Anwendung bei uns nicht weiter verfolgt.  
    + es sieht so aus. als ob wir die verschlüsselte Installation via Callamares-Installer aktivieren!

### Wie zu ändern

+ **sys-admin-grub2_de.md**  
    Status: OLD  
    Der Bereich mit Bezug zu Grub legacy ist obsolet.

### Wer machts

+ **Vorbereitung zur Veröffentlichung als PDF -> von hhl und akli**  
    Stand April 2021:  
    Im wesentlichen erledigt. Die genaue Beschreibung steht in der Wiki-Datei **DE_Erledigt:-Was-Wie-Wer.md**
     
    Befehl zum generieren der PDF's (Benutzt das Script "md2pdf". Einstellungen dort vornehmen.):
    
    ~~~
    <pfad_zu>/development/md2pdf Datei_1.md -o Datei_1.pdf
        oder
    <pfad_zu>/development/md2pdf Datei_1.md Datei_2.md Datei_3.md ... -o Datei.pdf
    ~~~
    
    Unklar ist zur Zeit, ob ein großes PDF-Dokument, oder für jede md-Datei ein PDF-Dokument erstellt wird.  
    Das entscheidet über die Aufbereitung der internen Link. Eventuell müssen die md-Dateien für die Verwendung in der Webseite und als PDF getrennt werden.
    Siehe: https://github.com/siduction/sidu-manual/issues/8


+ **Interne Link -> von akli**  
    Anpassung der internen Links auf die Verzeichnisstruktur des zukünftigen Servers.  
    Kann ich erledigen, wenn es denn soweit ist.
