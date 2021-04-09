## Was ist aufgefallen, wie zu ändern, wer macht es?

### Aufgefallen

+ **hd-install-crypt_de.md**  
    Status: OLD  
    wegen mangelnder Anwendung bei uns nicht weiter verfolgt.

+ **inet-wpa_de.md**  
    Status: OLD  
    noch nötig?

+ **pdf_de.md**  
    Status: OLD  
    Wozu ist die Seite gut?

### Wie zu ändern

+ **sys-admin-grub2_de.md**  
    Status: OLD  
    Der Bereich mit Bezug zu Grub legacy ist obsolet.

### Wer machts

+ **Vorbereitung zur Veröffentlichung als PDF -> von akli**  
    Pandoc Befehl:  
    pandoc -N --toc -p --pdf-engine=lualatex -V geometry:margin=20mm -V sansfont="Liberation Sans" -V monofont="Liberation Mono" -V fontsize=10pt -V linkcolor=blue ./lamp-apache_de.md -o ../de_pdf/lamp-apache_de.pdf
    
    Das Ergebnis ist vertretbar, aber noch nicht optimal. Terminal Ein- und Ausgaben sind nicht grau hinterlegt und im Text als solche schlecht erkennbar.  
    Zusätzliche Hinweise:  
    latex: \usepackage{framed}  
    https://pandoc.org/demos.html Nr. 13 + 14

+ **Interne Link -> von akli**  
    Anpassung der internen Link auf die Verzeichnisstruktur des zukünftigen Servers.  
    Kann ich erledigen, wenn es denn soweit ist.