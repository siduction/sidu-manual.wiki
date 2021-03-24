## Introduction
At the beginning of the newly created Markdown files there is a note with the RC status in the "INFO AREA FOR AUTHORS".  
My suggestion: We use the levels RC1 - RC3.

## RC Definition
* **RC1:**
    * Content updated, obsolete removed, new added, order adjusted if necessary.
    * External links checked and updated.
    * Internal links updated to "file_en.md" (no use of "\_OLD\_" or "\_WIP\_"). This is important for testing. They will be changed to ".html" by script when published.
    * Edit layout. Heading hierarchy, use of the three inline span areas, table of contents, lists, tables, horizontal lines e.g. to separate chapters.
* **RC2:**  
The status is achieved when the following points have been passed successfully. If there is a need for improvement, enter an appropriate note with date in the "INFO AREA FOR AUTHORS" and leave it in RC1.
    * Content checked by a competent person.
    * Spell check.
    * Check layout.
* **RC3:**  
This is the immediate publication candidate. Either correct errors immediately, or downgrade to RC1 with appropriate notation for more substantial work.
    * Check content by a second, knowledgeable person.
    * Finally, check layout, spelling and all links.

## Other  
The special CSS code for the warnings, code and span areas is not available on github. The test of the layout should therefore be done locally on your own PC with the settings described in the readme. 

## 2021-02-08 
For the creation of the html files I use pandoc with the template  
https://github.com/siduction/sidu-manual/tree/WIP/development/pandoc_template.html5  
command as follows on my own PC in the "/en" folder  
pandoc -s --template=/\<your-folder\>/development/pandoc_template.html5 --toc -o ./welcome_en.htm ./welcome_en.md

---

Status Author: akli, 2021-24-03 translated: hhl
