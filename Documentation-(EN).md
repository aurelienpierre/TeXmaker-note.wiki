## Aim of this programm

Taking notes with LaTeX, especially during science and maths lectures, can be very powerfull thanks to the index and table of contents auto-generation features. But it can be very long and tough when you want to render complicated graphics and figures on the fly. In this case, it can be a good idea to draw figures by hands, with graphical interfaces like graphic tablets or tablet pc.

But how to interface graphic devices with LaTeX in order to improve efficiency during note-taking ?

In this purpose, I have written a cross-platform script in Python to interface manuscript note-taking and LaTeX code.

## Platforms

TeXmaker-note has been tested on Ubuntu Linux 12.04 and 14.04.

Written in Python, it is virtually compatible with Mac OS, Windows and all Linux/Unix distributions, as far as they are running a Python interpreter, although it's **untested on Windows** (nobody ain't time for that).


## Requirements

A LaTeX editor is strongly recommended, but not mandatory. I recommend TeXmaker, which is cross-platform as well and is one of the most "What You See Is What You Get" LaTeX editor. It allows the user to set highly customized macros and routines directly in the software. http://www.xm1math.net/texmaker/

The package PDFcrop is mandatory to crop figures before inserting them. It is provided by 'texlive-extra-utils' package on TeXlive distributions. Google it to know how to install it on other LaTeX distributions

Xournal is mandatory to draw manuscript figures. It is a free and cross-platform software too, which supports advanced stylus features like eraser and pression sensibility. http://www.xm1math.net/texmaker/

And of course, this script requires a Python runtime. http://www.python.org/

## Installation

Put the files `pyperclip.py` and `texmaker-note.py` in a convenient directory, such as "texmaker-note" directory somewhere in you personal folder.

Then, give executions rights/permissions to all the scripts. In Linux/Unix, run the command :

  `chmod -R 750 COMPLETE_PATH/texmaker-note`
  
where COMPLETE_PATH is the absolute path of your directory beginning by '/' (e.g. /home/user)

Then, in TeXmaker, add a new user command with the command (In "User" menu) :

  `python COMPLETE_PATH/texmaker-note/texmaker-note.pyc`

## Usage

1. Run the script `texmaker-note.py` from TeXmaker user commands or from where you want (desktop lancher, shortcut, ...)

2. A Xournal window will open. Draw what you have to draw, then type `Ctrl + E` to export your figure in PDF (it will be save automatically in the correct directory so don't change default saving directory), then `Ctrl + S` and `Ctrl + Q` to save and quit Xournal.

3. Now, the right code to include your figure (e.g. `\includegraphics[scale=1]{img/img-1.pdf}`) is stored in your clipboard, you just have to paste it (`Ctrl + V`) when you want in your .tex file.

Please notice that exporting to PDF is mandatory to include the graphics in a .tex document. The window displays an A4-size document, but it will be automatically cropped before inserting (margin will be deleted).

All PDF and xournal files are stored in an `/img` subdirectory of the current working directory (basically, the directory where your current .tex file is saved if you are running the script through TeXmaker).

You don't have to manage the number of your images : the first hand-written image genereted is called `img-1.pdf`, and other are automatically called `img-2.pdf`, `img-3.pdf` etc. The index number of the next image to be genereated is stored in an `index` file saved in `/img` subdirectory, so the script can remember where it stopped last time, even if you have restarted your computer.

If you want to later edit your original Xournal file, you would better to copy/paste its content in a new file opened with Texmaker-note program (or re-export in PDF, crop it and change its name by yourself).

## Ways to improve the script

For now, Xournal doesn't allow to save and export files directly from command line, thus the user has to do it himself and can only spare time by using shortcuts. It would be great to implement automatically saving and exporting while closing Xournal.

The hook placing the right code (`\includegraphics[scale=1]{img/img-1.pdf}`) in the clipboard is also boring, but it is the only way I founded to keep the script cross-platform.
