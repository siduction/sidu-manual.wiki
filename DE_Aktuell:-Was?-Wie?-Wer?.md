## Was ist aufgefallen, wie zu ändern, wer macht es?

### Aufgefallen

+ **hd-install-crypt_de.md**  
    Status: OLD  
    wegen mangelnder Anwendung bei uns nicht weiter verfolgt.  
    + es sieht so aus. als ob wir die verschlüsselte Installation via Callamares-Installer aktivieren!

+ **inet-wpa_de.md**  
    Status: OBSOLET
    noch nötig?  
    NEIN, ich entferne diese Datei nächste Woche, vorausgesetzt es gibt kein Wiederspruch!  
    + ~~Da bin ich mir unschlüssig, eigentlich obsolet, nur es gibt noch Menschen die gerne ohne Network-Manager arbeiten,~~ 

+ **pdf_de.md**  
    Status: OLD  
    Wozu ist die Seite gut?  
    + absolut sinnfrei, es gab mal die Möglichkeit, IIRC, das Handbuch als PDF zu generieren und aus dem Netz als solches zu laden. Kann wech! Es könnte ehemals ein header zum PDF gewesen sein!?  
    + Status. Gelöscht!
      
+ **ntp-server_de.md**  
    Status: OLD  
    nur noch für systemd Gegner interessant!  
    ~~noch nötig? bzw müssste auf systemd umgeschrieben werden~~  
    + siduction ist seit 2013 kein systemd Gegner. Also entfernen.  
    + Status. Gelöscht!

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
    
+ **Lösung code-Blöcke \~~ Grau hinterlegt**  
    (akli: Das Ergebnis sieht sehr gut aus! Danke hhl)
    1. Header datei anlegen zB. header.tex  
       Mit folgendem Inhalt (Ich habe die kommentierten Optionen zu Testzwecken im header belassen, diese sollten in der finalen Version entfernt werden):

    ~~~
    % Contents of pandoc-header-pdf.tex

        % german language support
        % you need to install texlive-lang-german
        % comment it out, if compiling for
        % another languge
        % maybe you need another lang package
        % for LANG=C (en) you don't need an aditional package
        \usepackage[ngerman]{babel}

        % new '# title', new page
        \usepackage{titlesec}
            \newcommand{\sectionbreak}{\clearpage}

        % header and footer
        \usepackage{fancyhdr}
            % extra side for the table of contents
            \fancypagestyle{toc}{%
            \fancyhf{}%
            \fancyhead[Re]{\thepage}%
            \fancyhead[Re]{\textsl{TABLE OF CONTENTS}}%
            \fancyfoot[C]{\thepage}}
            
            % define header and footer
            \pagestyle{fancy}
            \fancyhead[C]{}
            \fancyhead[L]{\textsl{\leftmark}}
            \fancyhead[R]{\textbf{siduction Manual}}
            \fancyfoot[L,R]{}
            \fancyfoot[C]{\thepage}
            \renewcommand{\headrulewidth}{0.4pt}
            \renewcommand{\footrulewidth}{0.4pt}

        % code-block style
        \usepackage{xcolor}
        \lstset{
            basicstyle=\ttfamily\footnotesize, 
            % fontsize definitions: scriptsize,small,tiny,normalsize
            % codeline numbering
            %numbers=left,
            %numberstyle=\scriptsize,
            %stepnumber=1,
            %numbersep=5pt,
            % code highlight
            %language=bash,
            %keywordstyle=\color[rgb]{0.13,0.29,0.53}\bfseries,
            %stringstyle=\color[rgb]{0.31,0.60,0.02},
            %commentstyle=\color[rgb]{0.56,0.35,0.01}\itshape,
            frame=single,
            framerule=0pt,
            framexleftmargin=5pt,
            framexrightmargin=5pt,
            framextopmargin=5pt,
            framexbottommargin=5pt,
            backgroundcolor=\color[RGB]{235,238,239},
            showspaces=false,
            showstringspaces=false,
            showtabs=false,
            tabsize=2,
            captionpos=b,
            breaklines=true,
            breakatwhitespace=true,
            breakautoindent=true,
            linewidth=\textwidth,
            xleftmargin=10pt,
            xrightmargin=35pt,
        }
    ~~~

    2. es muss xcolors und texlive-latex-extra installiert sein, was noch wird sich durch Fehlermeldungen herausfinden lassen!
    3. es muss die Option <code>--listings -H ../Pfad/zu/header.tex</code> dem pandoc Befehl hinzugefügt werden.        
    **pandoc -N --toc -p --pdf-engine=lualatex --listings -H ../../development/pandoc-header-pdf.tex -V geometry:margin=20mm -V mainfont="Liberation Sans" -V sansfont="Liberation Sans" -V monofont="Liberation Mono" -V fontsize=10pt -V linkcolor=blue ./lamp-apache_de.md -o ../de_pdf/lamp-apache_de.pdf**
    
    4. Hier gestohlen:  
    https://tex.stackexchange.com/questions/179926/pandoc-markdown-to-pdf-without-cutting-off-code-block-lines-that-are-too-long  
    https://mirror.dogado.de/tex-archive/macros/latex/contrib/listings/listings.pdf
    
    5. Wenn die Schrift global serifenfrei wäre, also sans, .... (habe ich noch nicht hinbekmmen) (Lösung: -V mainfont="Liberation Sans". Dies hat zur Folge, dass die Schriftgröße im code-Block (header.tex) angepasst werden muss!)
    
    6. ~~Ich habe eine **header.tex** Datei unter **de_md/** zur Nutzung und testen abgelegt.~~  
    Verschoben nach **development/pandoc-header-pdf.tex**, dies ist zurzeit der richtige Ort für solche Dateien!  
    Bitte Pfad zum header beachten!
    
    7. Auch habe unter develeopment/ ein script abgelegt md2pdf.  
    Einfachste Art es zu testen ./md2pdf <infile> -o <oufile>  
    Es kann an die jeweiligen Gegebenheiten angepasst werden, es unterstützt auch die --language Variable.  
    Im Grunde ist der riesige pandoc Befehl da rein-gepackt mit der möglichkeit ihn leicht zu modifizieren.
    
    8. im Odner development zum testen folgenden Befehl ausführen, es entsteht dort dann ein test-manual.pdf es kann auch ein anderer
    Ausgabe Pfad gewählt werden. zB. -o ~/Dokumente/test-manual.pdf oder oder oder, es ist nur ein Test zur Anschaung des Ergebnisses!
    
    ~~~
    ./md2pdf ../data/de_md/welcome_de.md ../data/de_md/wel-quickstart_de.md ../data/de_md/lamp-apache_de.md ../data/de_md/inet-iwd_de.md -o test-manual.pdf
    ~~~
    
    

+ **Interne Link -> von akli**  
    Anpassung der internen Links auf die Verzeichnisstruktur des zukünftigen Servers.  
    Kann ich erledigen, wenn es denn soweit ist.
