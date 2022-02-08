This section is a work-in-progress (WIP).

This guide is for Windows OS only. Linux users do not need to change the metadata, as the OS automatically detects the weights like Apple's OSes.

## Preparation
1. [Notepad++](https://notepad-plus-plus.org/downloads/).
2. [Python 3](https://www.python.org/downloads/). [Guide to install here](https://www.ics.uci.edu/~pattis/common/handouts/pythoneclipsejava/python.html).
3. Downloaded Apple fonts, especially fonts you want to change their metadata (except Regular weight  -- Italic variant needs to be changed though).

## Installation
1. Open command prompt by pressing the <kbd>⊞ Win</kbd> + <kbd>R</kbd>, then type ``cmd``.  
(Or install [Windows Terminal](https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701) from Microsoft Store and search it in the Start menu on Windows 10/11.)
2. Verify that Python 3 is installed correctly by typing ``python``.  
![](https://i.imgur.com/uyAdhwL.png)  
To exit, type ``exit()``. This will go back to the Windows command line.  
![](https://i.imgur.com/ndwyU5D.png)
3. Install **fonttools**. Type the following command: ``pip install fonttools``. Verify it is installed by typing ``fonttools``.
4. Type <code>ttx </code> (space included behind "ttx"), then drag-and-drop the .otf font file into the command prompt window.  
For example, it will look something like this: ``ttx "D:\SF Pro\SF-Pro-Text-RegularItalic.otf"``
5. Wait until it finishes generating the .ttx file. It's in the same folder of the .otf file you've dropped.
6. Open .ttx file with Notepad++.
7. Check the value cheatsheet here (link coming soon). Use <kbd>Ctrl</kbd> + <kbd>F</kbd> to find the value.  
After changing the value, save the file.
8. Now type <code>ttx </code> (space included behind "ttx") again, but drop the modified .ttx file into the command prompt window. This will generate the .otf file based on the changes. Don't worry, this won't overwrite the original .otf file, the new file has ``#1``, ``#2``, etc. in filename. For example, ``SF-Pro-Text-RegularItalic#1.otf``