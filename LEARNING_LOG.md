# Learning Log

4 basic Git cmd

- git status: to see what file/folder has changed
    O/P color:
        Red-> [file changed, but NOT prepared to be staged for next commit]
        Git sees the files are changed, but is not included in next commit
        Green-> [file prepared and is staged for commit]
        Git sees that the file is prepared and will include in the next commit cmd.

- git add .: tells Git that "all current changes and prepare for the next commit"
    Refers to everything in the current folder and subfolders.

- git commit -m "Desciption what tp do":
    Used to commit a staged changes with a message directly from the cmd line.
    -m-> Lets me provide a commit msg directly instead of opening a editor.

- git push: Sends my changes to GitHub
    Uploads the commits from my computer to a remote repository(usually GitHub)

