# Learning Log

DAY 0

4 basic Git cmd

- git status: to see what file/folder has changed
    - O/P color:
        - Red-> [file changed, but NOT prepared to be staged for next commit]
        - Git sees the files are changed, but is not included in next commit
        - Green-> [file prepared and is staged for commit]
        - Git sees that the file is prepared and will include in the next commit cmd.

- git add .: tells Git that "all current changes and prepare for the next commit"
    -Refers to everything in the current folder and subfolders.

- git commit -m "Desciption what to do":
    - Used to commit a staged changes with a message directly from the cmd line.
    - -m-> Lets me provide a commit msg directly instead of opening a editor.

- git push: Sends my changes to GitHub
    - Uploads the commits from my computer to a remote repository(usually GitHub)

-------------------------------------------------------------------------------------------------------------------------

DAY 1

- HTML basics: tags, attributes, headings, lists, links
    "!DOCTYPE html" - Important tag and its importance.
    HTML tags: Head, Title, Body, Headers(1 to 6), Unordered list(ul), List(li), Paragragh(p), Anchor(a) and Hypertext Reference(href) and how to add a link which reroutes to the source of the link page

- git pull: Retreives the recent changes done to a project(either a web based changeor another developer working on the same project who has commited recent changes)

- git rm 02-html-css/test.txt : Removes the file/folder from the project.
    Does not need to use git add . cmd as git rm performs both removal and makes sure the changes are prepared for commit cmd.

- start file name(along with correct file path): Runs the HTML code in a web page to display the code.

-------------------------------------------------------------------------------------------------------------------------

DAY 2

- header wraps the intro area at the top of the page: your name and a short tagline.
- main wraps the central content, the part the page is really about. There should be only one per page.
- footer wraps the closing area at the bottom.
- Everything is still inside body. These tags sit inside it and organise it.

- div is a generic box that says nothing about its content.
    header, main and footer are labelled boxes. Screen readers use them so blind users can jump straight to the main content. Search engines use them to understand your page. And on Day 3, CSS will use them to place and style each area.
- RULE: use a meaningful tag when one fits, and div only when none does. The page looks identical today, and the difference shows up later.

- img src="" alt="" -> used to add images in a webpage.
- "a href="">img src="" alt="">" -> to make a image into a clickable link.

-------------------------------------------------------------------------------------------------------------------------

DAY 3

- "Copy-Item path1 path2" cmd - used to copy the same content from path 1 to path 2.
    
-  " link rel="stylesheet" href="filename.css" "
    link -> in the HTML connects the two files. rel="stylesheet" says what the file is, and href says where it lives. Like img -> it has no closing tag, and it uses a forward slash for paths if you ever put the CSS in a folder.

- CSS: [Always ends with a semi-colon symbol else the CSS fails to run]
    - Silent Failures -> semicolon missing, misspelled property and "link" tag in HTML code, leads to silent failures.
    - font-family, background-color, color.  [When 2 rules are mentioned for the same tag in a CSS file, the more specific a tag wins the battle(SPECIFICITY)]
    - body/header/footer/main {} -> Called as selector. It says which part of the page to style.
        - The curly braces { } hold the styling rules for that selector.
    - font-family:  font-family is the property, meaning what to change.
    - background-color and color -> changes the BG and color of text.
    - "body/header/footer/main h1 { ... }" -> styles only the main heading in the tags mentioned only.

    - "img { width: 200px; height: 200px; }" -> modifies the image size to be displayed in the page.     
    - Padding(padding: 20px 60px) -> Works as a FRAME for the entire tag it is mentioned in[Padding is space inside a box]  
        - [20(1st value) represents the VERTICAL(Top and Bottom) and 60(2nd value) represents the HORIZONTAL(Left and Right)]
    - Margin(margin-bottom: 30 px) -> Margin is space covering outside the padding. [padding is steel box and margin is the box covering the steel box when delivered]
    - Align text(text-align: center) -> Aligns the content(image and text) in the tag used.        
    - "border-radius: 50%" -> Changes the border radius of the image.
    - Format Document, or press Shift + Alt + F -> corrects the CSS spacing for indentation.

- Back ground -> "#F5F3EE"
- Dark text color -> "#263238"
- Calm accent color -> "#7895B2"

-------------------------------------------------------------------------------------------------------------------------

DAY 4

- Classes: A label which is assigned to a particular tag where only that tag is affected ad not the entire page as per the CSS style mentioned in the class.
    - Acts as a badge (class= "abc")
    - Class names should not contain spaces in them when declaring. Instead use hypen to name the badge in them.
    - In CSS file, declare it using a dot(.) before the badge.
    - Follow color contrast when adding CSS styles.

-------------------------------------------------------------------------------------------------------------------------
