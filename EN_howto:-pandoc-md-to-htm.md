## pandoc template

## name / place

+ Name: pandoc_template.html5
+ In folder: /development

## Content

It contains the non-standard and extended css formatting, which is written in the header of the HTML files and corresponds to the extensions of the Firefox module "Markdown Viewer Webext".

## Usage

The call to create the .htm files is (in one line):  
pandoc -s --template=/<path_to>/development/pandoc_template.html5 --toc -o /<path_to>/data/<filename>_en.htm /<path_to>/data/<filename>_en.md

### Title and heading 1st order (#)

The title that appears later in the .htm **must be in the first line of the .md file**.  
The notation is:

% \<my title**.

It replaces the previous 1st order headings (a #).

### Headings 2nd, 3rd, 4th order (##, ###, ####).

The headings of the 1st to 3rd order are evaluated for the automatically created table of contents. Since no 1st order headings are to be used in the text, the table of contents has only two levels and thus does not become excessively large.

For a good layout, please insert a horizontal line before the 2nd order headings. This looks like this in the source text:

~~~
Text of previous paragraph ends here.
  (blank line)
---
  (blank line)
## Heading 2nd order
~~~

Status Author: akli, 2021-24-03 translated: hhl
