# Welcome to the sidu-manual wiki!

"files.md" should be marked as **"files_WIP_.md "** (Work In Progress) as long as they are being edited!

(Alternatively, you could create a **branch WIP** and work in that, merging with the **master branch** every now and then).

19.08.2020, updated 3.12.2020:  
We have the branch "WIP". Please only work on the manual in it. As long as there is no md file with status "RC1" or higher, the original html files remain.

Please observe the following file naming convention:
+ **"file_OLD_en.htm "** -> Original (old) files of the manual.
+ **"file_OLD_en.md "** -> Files converted from html but not yet edited.
+ **"file_WIP_en.md "** -> Files that are edited.
+ **"file_en.md "** -> Files whose content has been updated. At least "RC1". As of this status, the "file_OLD_en.html" is removed. 
+ **"file_en.htm "** -> Files that were created from "file_en.md" using pandoc. See in the wiki: *howto: pandoc for ".md" to ".htm "*.

End 19.08.2020, updated 3.12.2020

[ List of pages to be edited](https://github.com/siduction/sidu-manual/wiki/Status-der-Handbuchseiten)

### Notes for authors of MarkDown documents within the siduction manual
#### The script "html2md.pl" written by me is located in the git-repo of the manual in the folder /sidu/development .
During the conversion of the German manual pages to md, some peculiarities occurred that should certainly be of interest to authors.

I followed the [GitHub Flavored Markdown Spec](https://github.github.com/gfm/) and tested the result with the **Markdown Viewer Webext** plug-in for Firefox.  
I used the following settings:  
markdown "github"  
code style "default  
and the additional css code

~~~ css
code {
    display: block;
    background-color: #E8E8E8;
    padding: 0.5em;
}
p code, li code {
    display: inline;
    colour: #C00;
    padding: 0.15em;
}
hr {
    height: 0.2em;
    background-color: darkgrey;
    border: 0;
    margin-bottom: 2em;
}
warning {
    display: block;
    background-color: yellow;
    line-height: 1.3em;
    font-size: 1em;
    padding: 10px;
}
~~~

Here is a brief overview.

-----
#### Highlighted text

Annotation:  
No parsing by MarkDown takes place within these areas. The additional text markings *, **, ` and ~~ have no effect on the text, but are displayed literal.

The **inline span-areas** are marked with  
Backtick \` `(normal text)`,  
asterisk and backtick \*\` *`(italic text)`*  
double asterisk and backtick \*\*\` **`(bold text)`**  
are displayed before and in reverse order after the text to be marked and without spaces.
~~~
Example:
**`(bold text)`**
~~~

The following standardisations have been made:

`<span class="highlight-1">` (formerly green text).  
`<span class="highlight-3">` (formerly magenta text, similar to visited links)  
`<span class="highlight-4">` (formerly brown text)  
`<span class="highlight-5">` (formerly light blue text)  
Conversion to `pattern text` (inline area, light grey background, text red)

`<span class="highlight-2">` (formerly red text)  
Conversion to **`Sample text`** (inline area, light grey background, text red and bold)

---

#### Qellcode, highlighted paragraphs

In HTML: `<pre>` and `<code>`

Remark:  
No parsing by MarkDown takes place within these areas either. The additional text markings *, **, ` and ~~ have no effect on the text, but are displayed literal. The same applies to the characters <, > and &. The notation \&gt; etc. is not necessary!

In the lines before and after the block, place three tildes at the beginning of each line "~~~". This has two important advantages over indenting by four spaces.

1. syntax highlighting can be realised by specifying the dialect after the first tildes.  
e.g.: ~~~ bash

    ~~~ bash
    user1@pc1:~$ $TEXT=something
    user1@pc1:~$ print "\t$TEXT\n"
        something
    ~~~

2. indentation within lists is the same for code blocks and text when using the tildes. If only space indentation is used for both functions, the overview and thus the readability is completely lost from the second level at the latest.

    In the example below, the indentations for both levels and functions are identical. Source code and screen display are the same except for the tildes that are not visible on the screen.
* Text
* ~~~
    Code_Block
    ~~~
    * Text

    * ~~~
        Code_Block_2
        ~~~
* Text
* Text

---
This is what the md code looks like:

~~~
* Text
* ~~~
    Code_Block
    ~~~
    * Text

    * ~~~
        Code_Block_2
        ~~~
* Text
* Text
~~~

-----

#### Warnings

Use `<warning>` as HTML tag for particularly important notes!  
This creates a block element with a yellow background and padding.  
For the title as a one-liner within the md emphasis bold `**` and for the content the HTML tag each on a separate line.

**<warning>Caution:</warning>**
<warning>
This will cause all data to be lost!
</warning>

This is what the Qulltext looks like:
~~~
<warning>**caution**</warning>
<warning>
This will cause all data to be lost!
</warning>
~~~

-----
#### Anchors

when creating .htm files with pandoc (with table of contents), anchors are created for all headings.  
Following the pattern:

~~~
<h2 id="the-heading">The heading</h2>.
~~~

The links in the .md files are then to be included accordingly.

~~`<div class="divider" id="pkill"></div>`~~
~~and~~
~~`<a name="paragraph_3">` (This is obsolete since HTML5)~~

~~The link to an anchor is possible in md without any problems, the anchor itself only in HTML!~~
~~This means that the anchors must be retained in the md document or written in HTML format during conversion.~~

----

Status 2020-12-04, Author: akli, 2021-24-03 translated: hhl, reviewed 2021-24-03. devil
