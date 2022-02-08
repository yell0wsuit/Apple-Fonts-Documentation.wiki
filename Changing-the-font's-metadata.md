This section is a work-in-progress (WIP).

This guide is for Windows OS only. Linux users do not need to change the metadata, as the OS automatically detects the weights like Apple's OSes.

## Preparation
1. [Notepad++](https://notepad-plus-plus.org/downloads/).
2. [Python 3](https://www.python.org/downloads/). [Guide to install here](https://www.ics.uci.edu/~pattis/common/handouts/pythoneclipsejava/python.html).
3. Downloaded Apple fonts, especially fonts you want to change their metadata (except Regular weight  -- Italic variant needs to be changed though).

## Steps
<ol>
<li>Open command prompt by pressing the <kbd>⊞ Win</kbd> + <kbd>R</kbd>, then type <code>cmd</code>.<br />
(Or install <a href="https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk70">Windows Terminal</a> from Microsoft Store and search it in the Start menu on Windows 10/11.)</li><br />
<li>Verify that Python 3 is installed correctly by typing <code>python</code>.<br />
<img src="https://i.imgur.com/uyAdhwL.png"><br />
To exit, type <code>exit()</code>. This will go back to the Windows command line.<br />
<img src="https://i.imgur.com/ndwyU5D.png"></li><br />
<li>Install <strong>fonttools</strong>. Type the following command: <code>pip install fonttools</code>. Verify it is installed by typing <code>fonttools</code>.</li><br />
<li>Type <code>ttx </code> (space included behind "ttx"), then drag-and-drop the .otf font file into the command prompt window.<br />
For example, it will look something like this: <code>ttx "D:\SF Pro\SF-Pro-Text-RegularItalic.otf"</code></li><br />
<li>Wait until it finishes generating the .ttx file. It's in the same folder of the .otf file you've dropped.</li><br />
<li>Open .ttx file with Notepad++.</li><br />
<li><a href="https://github.com/yell0wsuit/Apple-Fonts-Documentation/wiki/Value-cheatsheet-and-name-metadata" target="_blank">Check the value cheatsheet here</a>. Use <kbd>Ctrl</kbd> + <kbd>F</kbd> to find the value.<br />
After changing the value, save the file.</li><br />
<li>Now type <code>ttx </code> (space included behind "ttx") again, but drop the modified .ttx file into the command prompt window. This will generate the new .otf file.<br />
Don't worry, this won't overwrite the original .otf file, the new file will have <code>#1</code>, <code>#2</code>, etc. in the filename.<br />
For example, <code>SF-Pro-Text-RegularItalic#1.otf</code></li><br />
</ol>