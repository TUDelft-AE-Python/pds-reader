```{role} python(code)
:language: python
```

# 1. Getting started
(ch:1)=

## 1.1. What is programming?
(sec:11)=

Ask a random individual what programming is and you will get a variety of answers. Some love it. Some hate it. Some call it mathematics, others philosophy, and making models in Python is mostly a part of physics. More interestingly, many different opinions exist on how a program should be written. Many experienced programmers tend to believe they see the right solution in a flash, while others say it always has to follow a strict phased design process, starting with thoroughly analysing the requirements (the 'bookkeeper' style). It definitely is a skill and personally I think a well written, easy to read and effective piece of code with a brilliant algorithm, is also a piece of art. Programming does not require a lot of knowledge, it is a way of thinking and it becomes an intuition after a lot of experience.

This also means that learning to program is very different from the learning you do in most other courses. In the beginning, there is a very steep learning curve, but once you have taken the first big step, it will become much easier and a lot of fun. But how and when you take that first hurdle is very personal. Of course, you first need to achieve the right rate of success over failure, something you can achieve by testing small parts during the development. For me, there aren't many things that give me more pleasure than to see my program (finally) work. The instant, often visual, feedback makes it a very rewarding activity.


``` {figure} /diagrams/1-thermostat.png
:width: 46%
:name: fig:thermostat
Flow chart of 'thermostat' algorithm
```

And even though at some stage you will also see the right solution method in a flash, at the same time your program will almost certainly not work the first time you run it. A lot of time is spent understanding why it will not work and fixing this. Therefore some people call the art of programming: "solving puzzles created by your own stupidity"!

While solving these puzzles, you will learn about logic, you will learn to think about thinking. 

The first step towards a program is always to decompose a problem into smaller steps, into ever smaller building blocks to describe the so-called algorithm. An algorithm is a list of actions and decisions that a computer (or a person) has to go through chronologically to solve a problem.

This is often schematically presented in the form of a flow chart. For instance, the algorithm of a thermostat that has to control the room temperature is shown in Figure  {ref}`link <fig:thermostat>`.

Another way to design and represent algorithms is using simplified natural language. Let's take as an example the algorithm to "find the maximum value of four numbers". We can detail this algorithm as a number of steps:


``` {card}
:class-header: sd-bg-light sd-font-weight-bold
Algorithm: Find the maximum of four numbers
^^^
<div style="font-family: Courier New; white-space: pre">
Let's call the 4 numbers a, b, c and d

if a &gt; b then make x equal to a, else make x equal to b

if c &lt; d then make y equal to c, else make y equal to d

if x &lt; y then make x equal to y

show result x on screen     
</div>
```


Going through these steps, the result will always be that the maximum value of the four numbers is shown on the screen. This kind of description in natural language is called "pseudo-code". 

This pseudo-code is already very close to how Python looks, as this was one the goals of Python: it should read just as clear as pseudo-code. But before we can look at some real Python code, we need to know what Python is and how you can install it. After that, we will have a look at some simple programs in Python, which you can try out in your freshly installed Python environment.

## 1.2. What is Python?
(sec:12)=

Python is a general purpose programming language. And even though until a few years ago Python was used more in the USA than in Europe, it has been developed by a Dutchman, Guido van Rossum. It all started as a hobby project, which he pursued in his spare time while still employed at the so-called Centrum Wiskunde \&Informatica (CWI) in Amsterdam in 1990. Python was named after Monty Python and references to Monty Python in comments and examples are still appreciated. The goals of Python, as Guido van Rossum has formulated them in a 1999 DARPA proposal, are:
- an <b>easy</b> and <b>intuitive</b> language just as <b>powerful</b> as major competitors
- <b>open source</b> , so anyone can contribute to its development
- code that is as <b>understandable</b> as plain English
- suitable for everyday tasks, allowing for <b>short development times</b> 

Guido van Rossum was employed by Google for many years, as this is one of the many companies that use Python. He briefly retired in 2019, only to return back from retirement to join the Development Division at Microsoft. As moderator of the Python language he used to be called the "benevolent dictator for life"until he stepped down from the position in July 2018.

A practical advantage of Python is that it supports many platforms (Windows, Apple, Linux) and that it is free, and so are all add-ons. Many add-ons have been developed by the large (academic) Python community. Some have become standards of their own, such as the scientific package NumPy/SciPy/Matplotlib. These scientific libraries (or modules as they are called in Python), in syntax(grammar) heavily inspired by the software package MATLAB, are now the standard libraries for scientific computing in Python. IEEE has named Python as the de facto standard programming language for data analysis.

Up to Python 3 all versions were downwards compatible. So all past programs and libraries will still work in a newer Python 2.x versions. However, at some point, Guido van Rossum, being the BDFL (Benevolent Dictator For Life) of Python, wanted to correct some fundamental issues, which could only be done by breaking the downward compatibility. This started the development of Python 3.0. For a long time Python 2.x was also still maintained and updated. This has stopped around 2018. 

An example of a difference between the two versions is the syntax of the {python}`print`-function, which shows a text or a number on the screen during runtime of the program:

``` {code-block} python
:caption: Python 2 vs. Python 3

# Python 2.x:
print "Hello world"

# Python 3.x:
print("Hello World")
```

(Other major differences relate to integer division and the {python}`input()`function. You will learn more about these concepts during the course).

Python is called a scripting language. This means that the Python source is interpreted when you run the program as opposed to needing to compile all program files first, then link them together with the correct libraries to make an executable and then run this. This is very user-friendly: there is no need to compile or link files before you can run the same program on any operating system: Windows, Apple's macOS or Linux. While many Python libraries are platform dependent, most are available on all three supported platforms.

The penalty for this is, depending on your program structure, sometimes some execution speed. Some runtime, often seconds or milliseconds, are traded for shorter development times, which saves time in the order of days or weeks. Note that Python libraries like NumPy and Scipy use very fast low-level modules, resulting in extremely fast execution times for scientific computing. By using a similar syntax, this is replacing MATLAB (which also uses a small scripting language) worldwide. Using vectorised programming and the NumPy library makes runtimes comparable with optimised C++ and Fortran for the scientific computing. The same mechanism allows fast graphics. For example for 2D graphics the Pygame graphics library, which is a layer over the very fast and famous SDL library, is also extremely fast.

Using an interpreter instead of a compiler, means you need to have Python, with its interpreter, installed on the computer where you run the Python program. Would you ever want to make an executable to avoid this requirement, there are modules, like distutils, or add-ons, like called Py2exe creating  self-contained application which does not need Python installed. Such an executable  will only run on the OS under which it was compiled.  How this should be done, is covered by a separate chapter of the reader, called 'Distributing your Python program'. Using the Inno Setup tool, you can make a installer for your application on Windows for example. This tool converts the complete folder with data and the program into one setup executable file, which is also covered in this chapter. 

## 1.3. Installing Python
(sec:13)=

For each platform there are several ways to install Python. In this reader we'll give instructions for Windows, macOS, and Linux for which we've found that they result in the least number of problems.

```{image} /images/windows.png
:width: 10%
```
### 1.3.1. Windows

In Windows there are three main ways to install Python; starting out with a plain package from the official distributor, using a bundle like Anaconda, and installing python through the Microsoft Store. 

We've found that the most robust way to install Python is by starting out with a plain installation of Python, from the official python website. Go to Python.org and download the latest version of Python 3 64-bits. (You can also check out the steps at Youtube: <https://youtu.be/-P7dVLJPows/> )

If you're installing Python a second time, then make sure you have uninstalled/removed any other versions of Python, using the Add/Remove Apps/Programs from the Settings/Configuration panel of Windows.

Once you've downloaded the installer, run it, and:
1. During the installation, when you get the dialog indicated below, make sure you tick the box 'Add Python 3.X to PATH'! (otherwise the Python package installer pip will not work)
   ```{image} /images/winpath.png
   :width: 60%
   ```
2. Choose 'Customize installation'
3. In the dialog that follows, check all options, especially 'install for all users'
4. Click 'Install' to start a full installation of Python


When the installation finishes you'll not only have Python, but also the Python package manager <b>pip</b> installed, which makes it relatively simple to install the other packages. Pip makes sure to download the exactly right version for your installation of Python and OS and will install it.

The next step is to install the Python packages you'll need during the course. In the Windows Start Menu, search for <b>command prompt</b> :
```{image} /images/cmdprompt.png
:width: 60%
```
Right-click on the result, and click 'Run as Administrator'.

In the command window that has opened, type <b><span style="font-family: Courier New">pip3 install numpy scipy matplotlib pygame</span> </b> 

```{image} /images/macos.png
:width: 15%
```
### 1.3.2. macOS

By default, macOS already has Python installed, on recent macOS versions even Python 3.8. However, these preinstalled versions have some issues, specifically with the installation of packages needed for the course. It is therefore required to install an additional version of Python on your Mac. The currently recommended method for this is to use the official Python installer from python.org:
1. In your browser, navigate to <python.org/> , and in the 'Downloads' menu, click on the download link of the current Python version for macOS.
2. Once downloaded, open the installer, which will give you the following dialog:
   ```{image} /images/macos-installer.png
   :width: 60%
   ```
   Follow the dialog steps. Unless you want a different installation location (not recommended), there's no need to make any changes to the default settings.
3. Once the installation is finished, a finder window is opened, showing the results of the Python installation.
4. To install the packages required for this course, you need to open a terminal. Simultaneously press the 'command' and space keys, type the word terminal, and press enter:
   ```{image} /images/open_terminal.png
   :width: 60%
   ```
5. In the terminal that has opened, type 
   <b><span style="font-family: Courier New">pip3 install numpy scipy matplotlib pygame</span> </b> .


```{image} /images/linux.png
:width: 15%
```
### 1.3.3. Linux

Python is usually installed by default on modern Linux distributions. To ensure that you have all the required packages, execute the following installation command:

- For debian-based distributions (Debian, Ubuntu, Mint Linux, ...):
  <b><span style="font-family: Courier New">sudo apt-get install python3 python3-numpy python3-scipy \\
  python3-matplotlib python-pygame</span> </b> 
- For RedHat-based distributions (RedHat, openSUSE, Fedora, CentOS, ...):
  <b><span style="font-family: Courier New">sudo zypper install python3 python3-numpy python3-scipy \\
  python3-matplotlib python-pygame</span> </b> 


### 1.3.4. Explanation of the installed modules

The description above installs a number of modules:
- SciPy and NumPy, which give you many tools for scientific calculations, also with large table or matrices.
- Matplotlib is a very useful plotter, which contains an interactive plot window from which you can save image to be used in your publications
- Pygame is a 2D graphics library, which allows you to make real-time animations using both shapes and image file, read individual keys from the keyboard, process mouse input, generate sound and play music files.  It is compatible with NumPy, and many other packages. It is easy to use and uses graphics acceleration hardware if available, but will also work without.
- Spyder is a working environment mainly used for interactively doing scientific computing (iPython).

If you ever want to install a package which is not found by pip, it might be useful to download the .whl (wheel file) which is used by pip, yourself from this site: <https://www.lfd.uci.edu/ gohlke/pythonlibs//> . Download the correct wheel file yourself, open a Command prompt, go to the downloads folder (with cd command)  and type “pip3 install” in the folder with this file followed by the filename, for example:

<span style="font-family: Courier New"><b>pip3 install</b> example-py39-x64-filename.whl</span>

## Working environments
### Working locally: (i)Python, the editor, and the file system
#### Choosing an editor: VS Code, IDLE, and others
### WebLab: working in an interactive environment
### Jupyter Notebooks
## Sneak preview: Test your installation and try Python
## Getting around: integrated and online sources of documentation