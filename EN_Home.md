# Welcome to the sidu-manual wiki!

We have the branch "WIP". Please work on the manual only in it.   
If you prefer to work online, use the [list of pages to work on](https://github.com/siduction/sidu-manual/wiki/EN_Status-manualpages) and click on a file.

**We need someone who can translate this document!**

## Notes for authors

of the MarkDown documents within the siduction manual.

I followed the [GitHub Flavored Markdown Spec](https://github.github.com/gfm/) and tested the result with the **Markdown Viewer Webext** plugin for Firefox. The settings used are in the file [/development/css_FF_Plugin_Markdown-Viewer-Webext](https://github.com/siduction/sidu-manual/blob/WIP/development/css_FF_Plugin_Markdown-Viewer-Webext).  
The plugin settings are:  
markdown "github"  
code style "default"

## File names

The file names of the new manual start with a four-digit number followed by a hyphen.  
The first two digits assign the file to the main group, e.g. "03XX-" for the main group "Installation".  
Digits three and four rank the file within the main group.  
Gaps in the sequence of digits are harmless for the generation of the .html files and the PDF and are useful for files that may be added in the future.

Files with the same name without a preceding four-digit number are used to improve and update previously published chapters.  
Other files without a preceding four-digit number are for chapters that will be added to the manual in the future.

## Overview MD code

### Title

Every .md file needs a title in the first line in the notation **`% My Title`**. The text of the title may be different from the first title used in the document. It is necessary for the creation of the .html files and will be displayed in the title line or tab in the web browser.

### Headings

+ Heading classes:  
  + **#**  
    Use only for main groups and only once in the first file of the main group.  
    Main groups are for example: "Installation", "System Administration" or "Network".  
  + **##** and **###**  
    Default in .md files.  
  + **####**  
    Rare to not encountered in .md files.  
    These headings are integrated by pandoc (LaTex) as bold text in the first line of the following paragraph. This leads to unexpected and undesired effects especially with following lists or tables. Most of the time a line with bold text makes more sense.  
+ Special characters  
  Allowed are the **space**, the **dot** and the **hyphen** or the minus sign.  
  Prohibited are these, and many more characters, because linking to headings with these characters is not possible:  
  
  ~~~
  , ; : ! ? ^ " ' ` ' " " § $ % & / \  
  ( ) { } [ ] + * ~ # | < > " " &#8482 &gth;
  ~~~
  
+ headings unique, concise and short  
  + Headings that may be linked to must be unique.  
  + Headings should be short.  
+ Use headings sparingly.  
  + Please use headings sparingly.  
    A headline, then a paragraph of two or three lines, then another headline is nonsense.

### Link to headings

If you want to link to manual internal pages, **the link **always** has to contain an anchor (#name-of-heading).

+ Correct spelling of the link  
  The file name is always followed by the hash "#" and the target heading (jump address or anchor).  
  Complete lower case applies and spaces are to be replaced by "-".  
  The following example refers to the heading "### Copyright legal and license information" in the .md document "0000-welcome_en.md".
  
  ~~~
  [See Copyright](0000-welcome_en.md#copyright-rights--and-license-notices).
  ~~~

+ headline lists  
  The files [headinglinks-en-by-file](https://github.com/siduction/sidu-manual/blob/WIP/development/headinglinks-en-by-file) and [headinglinks-en-by-text](https://github.com/siduction/sidu-manual/blob/WIP/development/headinglinks-en-by-text) support you when linking to manual internal pages.

### Highlighted text

No parsing by MarkDown takes place within these areas. The additional text markups **\***, **\*\***, **\`** and **\~~** have no effect on the text and are represented literal, just like coded characters **`&gth;`**.

+ **inline areas** are indicated with  
  Backtick \` `(normal text)`,  
  asterisk and backtick \*\` *`(italic text)`*  
  double asterisk and backtick \*\*\` **`(bold text)`**  
  are displayed before and in reverse order after the text to be marked and without spaces.
  
  ~~~
  Example:
  **`(bold text)`**
  ~~~

+ **paragraphs, source code**.  
  Insert a blank line before and after each block. The first and the last line consists of three tildes "\~~~". This has two important advantages over indenting by four spaces.  
  + Syntax highlighting can be realized by specifying the dialect after the first tildes. e.g.: \~\~\~sh  
  + Indentation within lists is the same for code blocks and text when using the tildes. If only space indentation is used for both functions, at the latest from the second level the overview and thus the readability is completely lost.  
    In the example below (with tildes), the indentations for both levels and functions are identical. Source code and screen display are the same except for the tildes which are not visible on the screen.  
    
    * Text

      ~~~     
      Code_Block  
      ~~~  

      * Text  

        ~~~  
        Code_Block_2  
        ~~~  

    This is what the md code looks like:

~~~
    * Text

      ~~~
      Code_Block
      ~~~

      * Text

        ~~~
        Code_Block_2
        ~~~
~~~

### Warnings

For particularly important notes, quote the lines: "> "  
This creates a quote (an indent with a gray vertical bar and grayed-out font) in MD, and a color-coded block element with padding in PDF and .html documents.

+ **Line breaks** within warnings:  
    Lines **must** end with **two spaces**!  
    Example:
    
    > **Attention**  
    > All data will be lost!

    This is how the Qulltext looks like:
    
    ~~~
    > **Attention**  
    > All data will be lost!
    ~~~

### Footer in the new files

The last line of the .md files contains the editing note in HTML notation:

~~~
<div id="rev">Last edited: 2021/05/04</div>        # year/month/day
~~~

It is right-aligned, scaled down and grayed out in .md files (local in FF only) and .html files.

### Tables, lists , link, other.

Everything else follows [GitHub Flavored Markdown Spec](https://github.github.com/gfm/), but with one exception.  
**Do not use horizontal lines**.

As of 2022/02/19, Author: akli
