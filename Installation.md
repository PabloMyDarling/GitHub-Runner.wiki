ghr is a very easy tool to install, and use! I actually have no idea how to upload my tool to tools like Homebrew or Chocolatey, so I made a little [installation script](https://github.com/PabloMyDarling/GitHub-Runner/blob/96734ade502739e7de4d2a3596d496b787818ea9/install-ghr.sh) to automate everything here. The installer requires ``git`` to be installed, so follow the steps [here](https://github.com/PabloMyDarling/GitHub-Runner/wiki/Installation#install-ghr-itself) to install it if you haven't already. And if you're on Windows, just change the extension to ``.bat``.  

But if you don't prefer laziness, the following teaches you how to install it yourself.
## Install dependencies

First are the dependencies, or the required tools for this tool to work. You'll need to download [Python3](https://www.python.org) and these following modules:  
- colorama
- requests (if you don't already have it downloaded once you install [Python3](https://www.python.org))

To install these 2 modules, you'll need to use [Python3](https://www.python.org)'s package manager called ``pip``. To use ``pip`` you need to use one of the following commands in the box:  

```
pip install colorama requests
```
...if you're on Windows
```
pip3 install colorama requests
```
...if you're on a UNIX based system, or the command above didn't work
```
python -m pip install colorama requests
```
..if none of the commands above worked, and you're on Windows
```
python3 -m pip install colorama requests
```
...if none of the commands above worked at all  

If NONE of those commands work, you should consider reinstalling [Python3](https://www.python.org), and this time tick ``Add to PATH`` if you're on Windows.

## Install ghr itself
To install ghr, you need to clone this repository with the ``git`` CLI, or the ``gh`` CLI, preferably the ``git`` CLI. To install the ``git`` CLI, you can enter one of the following commands depending on your operating system...
```
brew install git
```
...on macOS with Homebrew
```
winget install --id Git.Git -e --source winget
```
...on Windows with winget
```
sudo apt-get install git
```
...on Linux with apt-get  

Then, you execute the following command to clone the repository to where your working directory is in the terminal...
```
git clone "https://www.github.com/PabloMyDarling/GitHub-Runner"
```

Now you have the ghr script to use. All that's left if to make it executable so it's easier to run it.
## Make ghr executable (UNIX-based systems only)
The reason why I'm only covering how to make ghr executable in a UNIX-based operating system is because I honestly don't know how to make custom commands on Windows, and UNIX-based systems are easier to make custom commands in. So...  

To make the ghr script executable, you'll first have to change your working directory in the terminal to where the ghr folder is with this command...
```
cd path/to/ghr
```
Of course, you need to replace ``path/to/ghr`` with the actual path to ghr. After that, you can execute this command to make the ghr script executable once you're in its parent folder...
```
chmod +x ghr.py
```
BUT, you still can't execute the script properly, because if you did execute it with ``./ghr.py``, the operating system will assume that it's BASH code, not Python. To solve this issue, you need to tell the operating system with what language this should run with. Of course, we want Python, so enter the following into the terminal and copy its output...
```
which python3
```
Then, go to the ghr script and append the output to the start of the file. BUT, make sure to add ``#!`` to the start of the path.  

Now, you need to move the file to the bin folder. The bin folder could be at one of the following locations:
- ``/usr/bin/``
- ``/usr/local/bin``
- ``/bin``

Wherever your bin is, you have to move the ghr script there with this command...
```
sudo mv ghr.py /usr/bin/ghr
```
This command moves the script to the bin and renames it to ghr.  

*And now you're done! Move on to the next section of the documentation.*