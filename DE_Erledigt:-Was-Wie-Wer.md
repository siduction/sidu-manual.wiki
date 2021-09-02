## Erledigt

### Aufgefallen

+ **inet-wpa_de.md**  
    Status: GELÖSCHT  
    noch nötig?  
    NEIN, ich entferne diese Datei nächste Woche, vorausgesetzt es gibt kein Wiederspruch!  
    + ~~Da bin ich mir unschlüssig, eigentlich obsolet, nur es gibt noch Menschen die gerne ohne Network-Manager arbeiten,~~ 

+ **pdf_de.md**  
    Status: GELÖSCHT  
    Wozu ist die Seite gut?  
    + absolut sinnfrei, es gab mal die Möglichkeit, IIRC, das Handbuch als PDF zu generieren und aus dem Netz als solches zu laden. Kann wech! Es könnte ehemals ein header zum PDF gewesen sein!?
      
+ **ntp-server_de.md**  
    Status: GELÖSCHT  
    nur noch für systemd Gegner interessant!  
    ~~noch nötig? bzw müssste auf systemd umgeschrieben werden~~  
    + siduction ist seit 2013 kein systemd Gegner. Also entfernen.

### Wie zu ändern

+ **sys-admin-grub2_de.md**  
    Status: RC1  
    Der Bereich mit Bezug zu Grub legacy wurde entfernt.

### Wer machts

+ **Vorbereitung zur Veröffentlichung als PDF -> von akli und hhl**  
    mittels Script **md2pdf** unter Verwendung von Pandoc mit LaTex
    
    + **Lösung code-Blöcke "\~~~" Grau hinterlegt**  
        (von hhl)
        1. Header Datei angelegt **pandoc-header-pdf.tex**  
           Inhalt mit diversen, teilweise kommentierten Optionen zu Testzwecken im header belassen.  
           (Farbige Überschriften, Code highlighting, numerierte Codezeilen, Umbruch von Codezeilen, Umbruch-Pfeile für Codezeilen)  
           Diese sollten in der finalen Version entfernt werden.  
        
        2. es muss xcolors und texlive-latex-extra installiert sein, was noch wird sich durch Fehlermeldungen herausfinden lassen!

        3. Hier gestohlen:  
        https://tex.stackexchange.com/questions/179926/pandoc-markdown-to-pdf-without-cutting-off-code-block-lines-that-are-too-long  
        https://mirror.dogado.de/tex-archive/macros/latex/contrib/listings/listings.pdf
    
    + Script **md2pdf** erweitert
    
        1. Ausführung des Scriptes im Ordner "data/de/" mit "../../development/md2pdf". Dazu die Pfade angepasst. Es werden nur die numerierten Dateien verwendet. Das PDF wird im Ordner "data/de/pdf/" abgelegt.
    
        2. Die für die Erzeugung von .html-Dateien notwendige Titelzeile wird automatisch in allen Dateien entfernt und nur in der ersten Datei der Titel, Autor und das Datum eingefügt.
    
    + Zeilenabstände der ersten Seite optimiert.
       
+ **Script zum Bereinigen der fertigen md-Dateien (RC3) -> von akli**  
    Datei "md-cleanup_RC3.pl" liegt im Verzeichnis /development .

+ **Scripte zur Erstellung der .html-Dateien**  
    Es sind die Scripte **md2html_pre.pl** und **md2html5.sh**. Letzteres ruft intern das erste auf. Die Scripte liegen im  Verzeichnis /development , ebenso wie das notwendige Template "pandoc_template.html5" mit den css-Codes.

    + Erstellung des PDF im Ordner "data/de/" mit "../../development/md2html5.sh".
       Die Dateien liegen anschließend im Ordner "data/de/html".

+ **Interne Link -> von akli**  
    Anpassung der Handbuch internen Link auf die Verzeichnisstruktur.
