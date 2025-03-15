ghr is a very easy tool to install, and use! I actually have no idea how to upload my tool to tools like Homebrew or Chocolatey, but worry not! I'll teach you how to build it yourself with no problem.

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

Now you have the ghr script to use!