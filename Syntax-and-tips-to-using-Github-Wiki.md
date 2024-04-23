By Adam Smith
# Table of Contents
1. [Top of Page](#top-of-page)
2. [First Header](#first-header)
3. [Below First](#below-first)
4. [Another Header (Linking to Headers)](#another-header-linking-to-headers)
5. [Making a Link to External Site](#making-a-link-to-external-site)
6. [Ending Notes](#ending-notes)
   - [Sub Header (Bullet Points)](#sub-header-bullet-points)
   - [New Lines](#new-lines)
   - [Despite Being a Sub Sub Header I Am Still Useful](#despite-being-a-sub-sub-header-i-am-still-useful)
7. [Adding Code](#adding-code)
8. [Creating a Table of Contents](#creating-a-table-of-contents)
9. [External Documents](#external-documents)
10. [TLDR](#tldr)

# Top of page
[Go to TLDR](#tldr)

Link used while making this: [Github Wiki Syntax basics](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

This document is meant to show how to use the GitHub wiki to create documentation. 

The first example is making a header called "First one!" This is done by doing the following: `# First one!` on a line itself. Notice how "First One!" in the last sentence looks cool. To do that all you do is use the 'battick' character. This is the character to the left of the 1 key and shares the key with the tilde. Simply enclose text with it and it will look good. `Like so.` The shift key also doesn't need to be held down (that is tilde).

Batticks also allowed for raw text so that `# not a header` doesn't create a new header.

# First Header

As you can see the header is bold and shows on the right side of the page under the page title. Let's make some more.

# Below first

This header will be displayed under the 'First one!' header.

# Another header (linking to headers)

And this header was made in a similar fashion `# Another header` on its own line. But what if I want to link people to headers in the event the header is very far down?

Well to do that simply use the following text `[Go to the first one](#first-one)`. Notice how the URL changes at the top of the page when clicked. In general, this is the format `[text to be shown](#header-to-go-to)`.  

> [!CAUTION]
> The URL portion is all lower case, no gap next to the pound sign, and dashes where spaces were

Click this: [Go to the first one](#first-one). Notice how the URL at the top changed to the header link and redirected you. 

# Making a link to external Site

If you want to make a link to a different site, click on the 2 paperclips tied together in the toolbar below the page title. Then enter the text and input the URL you want to go to. 
For example, this link is a quick guide in getting started with git hub wiki syntax:
[The ultimate guide](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

# Ending Notes
Notice in the top right your 'Edit Mode' should be set to 'Markdown' when editing. This the markup script language GitHub uses. In addition to headers, you can do subheaders via `## Sub header` on its own line.

## Sub header (bullet points)

Notice the change on the right.A subheader now appears under 'Ending notes'.

You make bullet points using the `- or *` symbol and indents (tab or spaces). Similarly using numbers to create a list

1. First
    - second
       - third
2. Example
    - ex1
    - ex2

You can make also make a horizontal line via `***` on a line by itself.
***
after line


### New Lines
An annoying caveat with this is making new lines. 
For example, right now I am editing this line on a different line (hit enter once)

And now I'm on a new line and I had to hit enter **twice** to do so.
Now check out sub sub headers.

### Despite being a sub sub header I am still useful

This will also change the right side. Finally, let's go back to the top since this is now long enough to tell it made a difference but first here's what happened if you have a typo: For linking headers

`[! is added](#first-one!)`: [! is added](#first-one!)

`[first is misplelled](#fist-one)`: [first is misplelled](#fist-one)

`[space after #](# first-one)`: [space after #](# first-one)

[Go to the table of contents](#Top-of-page)

# Adding code
Say your doc is about making a function with python and you want to add some code in. Simply copy and paste your code put into a block with 3 batticks ` ``` `

```
dec exampleFuncion(self, first, second):
    return first + second
```

But my IDE has colors and I need those!! No fret. Reference this link 
[More on code block](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks)
Or use this ` ```python` for the first 3 batticks

```python
dec exampleFuncion(self, first, second):
    return first + second
```

# Creating a table of contents
No one wants to shift through their wiki after making it and manually create a table of contents, so use chatGBT for that. Use this prompt

`I am making a github wiki page for a project. Can you generate a table of contents for it using the Markdown Language? <copy and paste full document>` By doing so I get the following for this document.

> [!CAUTION]
> If you're working in an industry (like the Department of Defense) and your company uses GitHub docs, DON'T DO THIS. Chat will learn potentially classified information and that is bad bad bad! Especially if the repo is mission critical. Instead, make a document scrapper bot to do it for you or consult long term staff on how its done

# Table of Contents
1. [Top of Page](#top-of-page)
2. [First Header](#first-header)
3. [Below First](#below-first)
4. [Another Header (Linking to Headers)](#another-header-linking-to-headers)
5. [Making a Link to External Site](#making-a-link-to-external-site)
6. [Ending Notes](#ending-notes)
   - [Sub Header (Bullet Points)](#sub-header-bullet-points)
   - [New Lines](#new-lines)
   - [Despite Being a Sub Sub Header I Am Still Useful](#despite-being-a-sub-sub-header-i-am-still-useful)
7. [Adding Code](#adding-code)
8. [Creating a Table of Contents](#creating-a-table-of-contents)
9. [External Documents](#external-documents)
10. [TLDR](#tldr)


If you're working on a regular doc (such as the read me) github will automatically create this for you. Go to this example (external repo) to see it

[Example Read me page](https://github.com/arsmith781/Sandbox#)
# External Documents
To add a google doc make sure the permission level of the doc is set to "Anyone with a link can access. 

[Google Doc Example](https://docs.google.com/document/d/1EHUoHCw2ZPESCM2W4YqSZSmlzTepDgtfYCqrp35o6y4/edit?usp=sharing)

To insert a word doc drag and drop it to the spot you want to insert it. when someone clicks on it it will download to their machine
[document exmaple.docx](https://github.com/arsmith781/Five-Guys/files/14174205/document.exmaple.docx)

***
# TLDR
Make a new header via `# Header name`. You can subheaders by adding more hashtags

To make a true new line you need to hit enter twice. To make a horizontal line use `***`

To link to a header use this `[text to show](#header-name)'. Note that everything is lower case, no space after hashtag, and the [] and () positions. Be sure to text you link is correct or else it will take you no where but look like a link.

To make text `Like this` use the "battick" character. This is to the left of the 1 key. 

See this link about making a table of contents and the disclaimer [Creating a Table of Contents](#creating-a-table-of-contents)

Insert a code block by copying and pasting your code surrounded by ` ```languange `. EX: ` ```python`

Reference this site for stuff like the caution block I used. Insert a link by hitting the 2 paperclips in the tool bar [Reference Doc](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

***
Contributors: Adam Smith