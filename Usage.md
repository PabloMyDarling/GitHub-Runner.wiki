Using ghr is simple. In this section of the documentation, you'll learn how to use ghr normally, its arguments and options, and how to handle errors.  
## Writing commands
ghr is a CLI, which means you need to use it in the terminal and cannot be handled by a graphical interface. All ghr commands start with ``python -m ghr``, nothing else. So when you run a command related to ghr, you should always start with the stated.  

The structure of the command is simple. The repository's main language comes first, then the repository's owner, name, and the branch you want to run, then the file you want to run. The command should look like this:
```ps1
python -m ghr {language} {repo-owner}/{repo-name}/{branch-to-run} {main-file}
```
That's pretty easy, isn't it?
## Arguments
ghr's main arguments are the following:
- **language:** *The language you want to run the repository in.*
- **repo-owner:** *The owner of the repository you want to run.*
- **repo-name:** *The name of the repository you want to run.*
- **branch-to-ran:** *The branch of the repository you want to run.*
- **main-file:** *The file you want to run from the repository.*  

The options for ``language`` are:
- python3
- html-css-js
- ghr (config opt)  

The ``python3`` option is to run normal [Python3](https://www.python.org) repositories. When you try to run one, remember to download its dependencies before using it. You can't use this option to run CLIs made with [Python3](https://www.python.org) like this one, since this tool doesn't accept arguments other than for itself. I'll try to work on it though!  

The ``html-css-js`` option is to run normal HTML-CSS-JS repositories. This option doesn't need a ``main-file``, because it'll always run ``index.html`` and no other file. This is pretty slow, since it uses ``http.server``, so that's why I'm gonna be working on a [Go](https://go.dev/) version of this CLI pretty soon.  

The ``ghr`` option is just an option to configure the CLI. But really, there's no other option for this option other than ``setup`` which creates a folder in your Documents to use to run these repositories. And yes, you'll need to run ``python -m ghr ghr setup`` before using this tool at all, or just create a folder called "``ghr``" in your Documents folder.  

## Error handling
This section will teach you how to fix all known errors or drawbacks.
### WARN: ghr is out-of-date!
This means that the ghr version you're running doesn't match the version on GitHub. To fix this, enter the following:
```ps1
python3 -m pip install --upgrade ghr
```
### ERROR: not enough arguments
This is pretty self-explanatory. You haven't entered enough arguments to properly run ghr. If this is happening while you're using the ``html-css-js`` language, please report the error to the [Issues](https://github.com/PabloMyDarling/GitHub-Runner/issues) section of this GitHub page.
### WARN: main file not required for html-css-js
Also self-explanatory. This warning usually comes on because you provided a main file for the command while using ``html-css-js``. If you didn't read anything before this section, you don't need to provide a main file for ``html-css-js`` because the command will always run ``index.html`` no matter what. And if there isn't an ``index.html``, it'll provide a file list.
### ERROR: files_dirname is empty!
This is an important error. You must report this issue to the [Issues](https://github.com/PabloMyDarling/GitHub-Runner/issues) section of this GitHub page, because then the tool wouldn't work.