Using ghr is simple. In this section of the documentation, you'll learn to master the ghr tool to run any [Python3](https://www.python.org) or HTML-CSS-JS project straight from GitHub.
## Arguments
For ghr to work properly, you need to give the proper types of arguments and the proper number of arguments. A usual ghr command has 3 arguments, but if you're using HTML-CSS-JS, you only need 2.  

The arguments are:

- **language:** The programming language to run the GitHub repo with. This can be either ``python3`` or ``html-css-js``.
- **repo-id:** This argument is split into 3 parts, which have a "/" between them:
    - **author:** The person who made the repository
    - **name:** The name of the repository
    - **branch:** The branch you want to run
- **main-file:** The file that you want to run. In an HTML-CSS-JS project, this is unnecessary, because it'll run its ``index.html``.  

The ghr tool doesn't have any options for arguments, and these arguments never change.

## Command structure
The command structure is the most important part of the tool. If you write your command wrong, then the tool will perform wrong. This is the command structure on UNIX-based systems...
```
ghr {language} {author}/{name}/{branch} {main-file}
```
And this is the command structure on Windows...
```
python3 ghr.py {language} {author}/{name}/{branch} {main-file}
```
This is the command structure in Windows because we didn't add the tool to PATH, so you can't execute it from anywhere. ***You have to execute it from the folder it's in.***  

Of course, you have to replace the curly brackets according to what's in them, otherwise the tool won't work.  

***That's it!***