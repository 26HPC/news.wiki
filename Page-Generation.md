# Head
The head will the following text:
```
<title>Neumann News</title>
<link rel="stylesheet" type="text/css" href="css/style.css">
<link rel="shortcut icon" type="image/png" href="img port/favicon.png" />
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible&display=swap" rel="stylesheet">
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```
# Masthead
The masthead uses the code `<iframe class="head-frame-two" src="header.html"></iframe>`, first thing inside the body.

# Title
Directly after the header’s iFrame, but before the first `section` tag, insert a `<div>` tag, with a class of `article-title`. Add the title text inside the `<div>` tag.

# Article Text
Add a `<section>` tag, with a class of `<content>`. Add the article’s text inside this tag. 

Each paragraph should be inside of its own `<p>` tag. These tags do not need a class or ID. 

# Byline
Add a `<div>` tag at the very top of the inside of the article-texts’s `<section>` tag. Give the `<div>` tag a class of `middle`. Write the name of the author, then a space, then a bullet symbol (`U+2022`, `&#8226;`, `•`), then another space, then write the date.

**IMPORTANT**: When generating the bullet, use the HTML code. Do not copy-paste the symbol.

For the date, write the three-lettered abbreviation of the month (with the first letter capitalized), then the number of the month’s day (with a zero before it if it is less than ten, ex: “09” instead of “9”), then the year. The year doesn't need to be labeled.

Example: 
> John Doe • Jan 01 2022

# Media
### Primary Media
Add a `<section>` tag, with a class of `infobox`. 

**IMPORTANT**: Make sure that this tag is directly above the `<section>` tag with a class of `content`.

The following items should be added inside the tag:
Add an image inside the tag; give it a class of `world-img`.
Directly after the image, add a `<p>` tag. Give it a class of `right`. Inside the tag, put an em-dash (`U+2014`, `&#8212;`, `—`), then a space, then the caption’s text.

**IMPORTANT**: When generating the em-dash, use the HTML code. Do not copy-paste the symbol.

Directly after the caption, add a `<p>` tag. Give it a class of `right`. Inside the tag, put a “digital camera emoji” (`U+1F4F7`, `&#128247;`, `📷`), then a space, then the source’s text.

**IMPORTANT**: When generating the “digital camera emoji”, use the HTML code. Do not copy-paste the symbol.

### Secondary Media
Add a `<div>` tag. If the text should float around the image, give the tag a class of `gallery-float`; if not, give it the class of `gallery`.

Add one or more image tags inside the `<div>` tag. Give each of them the class of `world-img`.

**Example of the class `gallery`:**

> ![unnamed](https://user-images.githubusercontent.com/122309354/212401130-d2f0556d-81c1-4d8e-b429-559a18a2fa14.png)

**Example of the class `gallery-float`:**
> ![unnamed](https://user-images.githubusercontent.com/122309354/212401420-007353a9-b0c6-4f3d-8918-8dd1de21f9e7.png)

# Summary
1. Title
2. “Infobox”<br/>
 a. Primary Media<br/>
 b.  Caption<br/>
 c. Source<br/>
3. Article<br/>
 a. Byline, Dateline<br/>
 b. Text<br/>

Use the file `template.html` in the main codespace as a template:
```
<html>
    <head>
        <title>Neumann News</title>
        <link rel="stylesheet" type="text/css" href="css/style.css">
        <link rel="shortcut icon" type="image/png" href="img port/favicon.png" />
        <link rel="preconnect" href="https://fonts.googleapis.com">
        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
        <link href="https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible&display=swap" rel="stylesheet"> 
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    </head>
    <body>
        <iframe class="head-frame-two" src="header.html" scrolling="no"></iframe>

        <div class="article-title">Title</div>

        <article>
            <section class="infobox">
                <div class="middle"><img class="world-img" src="img port/example.svg"></div>
                <div class="right"><p>&#8212; Image Caption and Source</p></div>
            </section>
            <section class="content">
                <div class="middle"><p>Author &#8226; Date</p></div>

                <p>
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit.
                </p>
                <p>
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit.
                </p>
                <p>
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit.
                </p>
                <p>
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit.
                </p>
                <p>
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit.
                </p>
                <p>
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit.
                </p>
                <p>
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit.
                </p>
                <p>
                    Lorem ipsum dolor sit amet, consectetur adipisicing elit.
                </p>
            </section>
        </article>

    </body>
</html>
```