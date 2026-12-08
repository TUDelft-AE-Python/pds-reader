```{role} python(code)
:language: python
```

# Getting started

## What is programming?

Ask a random individual what programming is and you will get a variety of answers. Some love it. Some hate it. Some call it mathematics, others philosophy, and making models in Python is mostly a part of physics. More interestingly, many different opinions exist on how a program should be written. Many experienced programmers tend to believe they see the right solution in a flash, while others say it always has to follow a strict phased design process, starting with thoroughly analysing the requirements (the 'bookkeeper' style). It definitely is a skill and personally I think a well written, easy to read and effective piece of code with a brilliant algorithm, is also a piece of art. Programming does not require a lot of knowledge, it is a way of thinking and it becomes an intuition after a lot of experience.

This also means that learning to program is very different from the learning you do in most other courses. In the beginning, there is a very steep learning curve, but once you have taken the first big step, it will become much easier and a lot of fun. But how and when you take that first hurdle is very personal. Of course, you first need to achieve the right rate of success over failure, something you can achieve by testing small parts during the development. For me, there aren't many things that give me more pleasure than to see my program (finally) work. The instant, often visual, feedback makes it a very rewarding activity.


``` {figure} /diagrams/1-thermostat.png
:class: dark-light
:width: 46%
:name: fig:thermostat
Flow chart of 'thermostat' algorithm
```

And even though at some stage you will also see the right solution method in a flash, at the same time your program will almost certainly not work the first time you run it. A lot of time is spent understanding why it will not work and fixing this. Therefore some people call the art of programming: "solving puzzles created by your own stupidity"!

While solving these puzzles, you will learn about logic, you will learn to think about thinking. 

The first step towards a program is always to decompose a problem into smaller steps, into ever smaller building blocks to describe the so-called algorithm. An algorithm is a list of actions and decisions that a computer (or a person) has to go through chronologically to solve a problem.

This is often schematically presented in the form of a flow chart. For instance, the algorithm of a thermostat that has to control the room temperature is shown in Figure  {ref}`link <fig:thermostat>`.

Another way to design and represent algorithms is using simplified natural language. Let's take as an example the algorithm to "find the maximum value of four numbers". We can detail this algorithm as a number of steps:


``` {code-block} text
:caption: Algorithm: Find the maximum of four numbers

Let's call the 4 numbers a, b, c and d

if a > b then make x equal to a, else make x equal to b

if c < d then make y equal to c, else make y equal to d

if x < y then make x equal to y

show result x on screen     
```


Going through these steps, the result will always be that the maximum value of the four numbers is shown on the screen. This kind of description in natural language is called "pseudo-code". 

This pseudo-code is already very close to how Python looks, as this was one the goals of Python: it should read just as clear as pseudo-code. But before we can look at some real Python code, we need to know what Python is and how you can install it. After that, we will have a look at some simple programs in Python, which you can try out in your freshly installed Python environment.

## What is Python?
Python is a general purpose programming language. And while nowadays its development is very much global, it was actually developed by a Dutchman, Guido van Rossum. It all started as a hobby project, which he pursued in his spare time while still employed at the so-called Centrum Wiskunde \&Informatica (CWI) in Amsterdam in 1990. Python was named after Monty Python and references to Monty Python are still there in the core of the programming language (if you know where to look!), and is always appreciated in comments and examples of your own work. The goals of Python, as Guido van Rossum has formulated them in a 1999 DARPA proposal, are:
- an **easy** and **intuitive** language just as **powerful** as major competitors
- **open source** , so anyone can contribute to its development
- code that is as **understandable** as plain English
- suitable for everyday tasks, allowing for **short development times** 

Guido van Rossum was employed by Google for many years, as this is one of the many companies that use Python. He briefly retired in 2019, only to return back from retirement to join the Development Division at Microsoft. As moderator of the Python language he used to be called the "benevolent dictator for life", until he stepped down from the position in July 2018.

A practical advantage of Python is that it supports many platforms (Windows, Apple, Linux) and that it is free, and so are all add-ons. Many add-ons have been developed by the large (academic) Python community. Some have become standards of their own, such as the scientific packages NumPy, SciPy, and Matplotlib, and several machine learning toolkits. These scientific libraries (or modules as they are called in Python), in syntax(grammar) heavily inspired by the software package MATLAB, are now the standard libraries for scientific computing in Python. IEEE has named Python as the *de facto* standard programming language for data analysis.

Up to Python 3 all versions were downwards compatible. So all past programs and libraries will still work in a newer Python 2.x versions. However, at some point, Guido van Rossum, being the BDFL (Benevolent Dictator For Life) of Python, wanted to correct some fundamental issues, which could only be done by breaking the downward compatibility. This started the development of Python 3.0. For a long time Python 2.x was also still maintained and updated. This has stopped around 2018. Currently, no major version update is foreseen; we will be on version three still for quite a while!

Python is called a scripting language. This means that the Python source is interpreted when you run the program as opposed to needing to compile all program files first, then link them together with the correct libraries to make an executable and then run this. This is very user-friendly: there is no need to compile or link files before you can run the same program on any operating system: Windows, Apple's macOS or Linux. While many Python libraries are platform dependent, most are available on all three supported platforms.

The penalty for this is, depending on your program structure, sometimes some execution speed. Some runtime, often seconds or milliseconds, are traded for shorter development times, which saves time in the order of days or weeks. Note that Python libraries like NumPy and Scipy use very fast low-level modules, resulting in extremely fast execution times for scientific computing. By using a similar syntax, this is replacing MATLAB (which also uses a small scripting language) worldwide. Using vectorised programming and the NumPy library makes runtimes comparable with optimised C++ and Fortran for the scientific computing. The same mechanism allows fast graphics. For example for 2D graphics the Pygame graphics library, which is a layer over the very fast and famous SDL library, is also extremely fast.

Using an interpreter instead of a compiler, means you need to have Python, with its interpreter, installed on the computer where you run the Python program. Would you ever want to make a self-contained executable to avoid this requirement, there are modules to help you do that. Note though that such an executable  will only run on the OS under which it was compiled.  How this should be done, is covered by a separate chapter of the reader, called [](ch:distributing).

## Installing Python

For each platform there are several ways to install Python. In this reader we'll give instructions for Windows, macOS, and Linux for which we've found that they result in the least number of problems.

```{image} /images/windows.png
:width: 10%
```
### Windows

In Windows there are three main ways to install Python; starting out with a plain package from the official distributor, using a bundle like Anaconda, and installing python through the Microsoft Store. 

We've found that the most robust way to install Python is by starting out with a plain installation of Python, from the official python website. Go to Python.org and download the latest version of Python 3 64-bits. (You can also check out the steps at Youtube: <https://youtu.be/-P7dVLJPows/> )

```{important}
If you're installing Python a second time, then make sure you have uninstalled/removed any other versions of Python, using the Add/Remove Apps/Programs from the Settings/Configuration panel of Windows.
```

Once you've downloaded the installer, run it, and:
1. During the installation, when you get the dialog indicated below, make sure you tick the box **'Add Python 3.X to PATH'**! (otherwise the Python package installer pip will not work)
   ```{image} /images/winpath.png
   :width: 60%
   ```
2. Choose 'Customize installation'
3. In the dialog that follows, check all options, especially 'install for all users'
4. Click 'Install' to start a full installation of Python


When the installation finishes you'll not only have Python, but also the Python package manager **pip** installed, which makes it relatively simple to install the other packages. Pip makes sure to download the exactly right version for your installation of Python and OS and will install it.

The next step is to install the Python packages you'll need during the course. In the Windows Start Menu, search for **command prompt** :
```{image} /images/cmdprompt.png
:width: 60%
```
Right-click on the result, and click 'Run as Administrator'.

In the command window that has opened, type `pip3 install numpy scipy matplotlib pygame`

```{image} /images/macos.png
:width: 15%
```
### macOS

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
   `pip3 install numpy scipy matplotlib pygame`.


```{image} /images/linux.png
:width: 15%
```
### Linux

Python is usually installed by default on modern Linux distributions. To ensure that you have all the required packages, execute the following installation command:

- For debian-based distributions (Debian, Ubuntu, Mint Linux, ...):
  `sudo apt-get install python3 python3-numpy python3-scipy python3-matplotlib python-pygame` 
- For RedHat-based distributions (RedHat, openSUSE, Fedora, CentOS, ...):
  `sudo zypper install python3 python3-numpy python3-scipy python3-matplotlib python-pygame`


### Explanation of the installed modules

The description above installs a number of modules:
- SciPy and NumPy, which give you many tools for scientific calculations, also with large table or matrices.
- Matplotlib is the default library for data visualisation, with a large variety of different graph types. It contains an interactive plot window from which you can save image to be used in your publications.
- Pygame is a 2D graphics library, which allows you to make real-time animations using both shapes and image file, read individual keys from the keyboard, process mouse input, generate sound and play music files.  It is compatible with NumPy, and many other packages. It is easy to use and uses graphics acceleration hardware if available, but will also work without.

If you ever want to install a package which is not found by pip, it might be useful to download the .whl (wheel file) which is used by pip, yourself from this site: <https://www.lfd.uci.edu/gohlke/pythonlibs//> . Download the correct wheel file yourself, open a Command prompt, go to the downloads folder (with cd command)  and type “pip3 install” in the folder with this file followed by the filename, for example:

`pip3 install example-py39-x64-filename.whl`

## Working environments
### Working locally: (i)Python, the editor, and the file system
When you work locally on your computer you'll need a suitable editor application to set up your working environment. Modern editors are targeted specifically at programming with one or multiple programming languages, and allow you to edit, run, and debug your programs. These applications are called IDEs, which stands for Integrated Development Environment. Which one you use, is very much a matter of taste. In the course we will use Visual Studio Code, which will also be available at the exam. Nevertheless, we will also briefly cover the use of the IDLE program, because it comes by default with the python installation, and because of its simplicity.

Though IDLE is a very useful IDE (Interactive Development Environment), there are some limitations:
- With large projects and many files it can become cumbersome to switch between different files
- Debugging facilities are limited

Next to VS Code and IDLE there are many other IDE's available online, with hypes coming and going from time to time.
#### Choosing an editor: VS Code, IDLE, and others

#### Configuring IDLE
There are a couple of settings that make using IDLE easier and safer:
- **Change Working Folder to My Documents\\Python** 

  In Windows, IDLE will by default start in the Python program directory (folder) and this will therefore also be your default working directory. This is dangerous because you may overwrite parts of Python when you save your own programs. Therefore make a shortcut on your Desktop in which we change the working folder to a more appropriate one. Right-click in the Start Menu on IDLE, select Copy and then Paste it on to your Desktop. Then right click Properties of this Shortcut and **change the working directory to the folder where you want to keep your Python code** (e.g. My Documents\\Python).
- **Add links to your documentation of the Help menu** 

  Start IDLE. Then if you have not already done so, select in the menu of the IDLE window, Options>Configure IDLE > General to add additional Help sources in the lower part of the property sheet. Download the documentation for Scipy (CHM files) and use the link to the pygame/docs site as well as the Matplotlib gallery.

- **Switching off the dialog box "Ok to Save?"** 

  By default, IDLE will ask confirmation for Saving the file **every time you run it** . To have this dialog box only the first time, goto Options>Configure IDLE>General and Select "No Prompt"in the line: **At Start of Run (F5)** . Now you can run your programs by pressing the function key F5. Now only the first time you run your program, it will prompt you for a locations and filename to save it, the next time it will use the same name automatically.
#### Configuring VS Code

### WebLab: working in an interactive environment
### Jupyter Notebooks
## Sneak preview: Test your installation and try Python
A starting guide wouldn't be complete without running your first test! To start, open the editor you've selected (IDLE or VS Code), and create a new empty file. Then, enter (or copy) the following four lines in this window and follow the example literally.

``` {code-block} python
:caption: Temperature conversion tool

print("Temperature conversion tool")
tempf = float(input("Enter temperature in degrees Fahrenheit: "))
tempc = (tempf - 32.0) * 5.0 / 9.0

print(tempf, "degrees Fahrenheit is about", round(tempc), "degrees Celsius")
```


Now try to run it! (in IDLE select **Run > Run Module**, in VS Code click the **play** button in the top-right of the window). Depending on your settings, you might get a dialog box telling you that you have to Save it and then asking whether it is Ok to Save this, so you click Ok. Then you enter a name for your program like `temperature.py` and save the file. The extension `.py`is important for Python, the name is only important for you. Then you will see the text being printed by the program (in IDLE this is in the window named "Python Shell". In VS Code it runs in the terminal area at the bottom of the window):

``` {code-block} text
:caption: Python shell output
>>>
Temperature conversion tool
Enter temperature in degrees Fahrenheit: 72
72.0 degrees Fahrenheit is about 22 degrees Celsius
>>>
```

Let's have a closer look at this program. It is important to remember that the computer will step through the program line by line. So the first line says:

``` {code-block} python

print("Temperature conversion tool")
```

The computer sees a {python}`print()`function, which means it will have to output anything that is entered between the brackets, separated by commas, to the screen. In this case it is a string of characters, marked by a " at the beginning and the end. Such a string of characters is called a text string or just string. When the computer prints this to the screen, it will also automatically add a newline character to jump to the next line for any next print statement (unless you specify otherwise, which will be explained later).

This is all that the first line does. The next line is slightly more complicated, and will be analysed in the next section.


`````` {card}
:header: Exercises section 1.4

**Exercise 1.4.1:** If you want to make it a bit more interesting, and harder for yourself, you could make a variation on this program. In much the same fashion, you could try to make a saving/debt interest calculator where you enter start amount, interest rate in percentage and number of years. To raise x to the power y, you use {python}`x**y`

```` {admonition} Answer
:class: tip, dropdown
For our savings/debt calculator we need three inputs from our user: the starting sum, the number of years to calculate the interest for, and the interest rate. We can use the {python}`input`command for this. Because {python}`input`returns a string variable, we need to convert the user input to numbers before we can use them:

``` {code-block} python

startsum = float(input("What is your starting amount to save?"))
nyears   = int(input("How many years do you want to save your money?"))
interest = float(input("What is the yearly interest rate (in percent)?"))
```

With the three numbers known we can calculate the resulting sum, and print it as a result back to the user:

``` {code-block} python

endsum = startsum * (1.0 + interest / 100.0) ** nyears
print(endsum)
```
````

---

**Exercise 1.4.2:** Make a program that computes the overall resistance for the circuit shown below, where your inputs are the three resistances ($R_A$, $R_B$, $R_C$).
```{image} /diagrams/1-resistance.png
:class: dark-light
:width: 40%
```

```` {admonition} Answer
:class: tip, dropdown
In this exercise we also need three inputs from our user, which we will convert to floating-point numbers before using them to calculate the total resistance:

``` {code-block} python

Ra = float(input("What is the resistance of resistor A?"))
Rb = float(input("What is the resistance of resistor B?"))
Rc = float(input("What is the resistance of resistor C?"))

Rab = (1.0 / Ra + 1.0 / Rb) ** -1

Rabc = Rab + Rc
print(Rabc)
```
````
``````

## Getting around: integrated and online sources of documentation
IDLE, our default editor supplied with Python, has an option to Configure IDLE and add items to the Help menu. Here a link to a file or a URL can be added as an item in the Help pull down menu.

The Python language documentation is already included,select them with F1, on-line they can be found at

<https://docs.python.org/3//> 

For Scipy and NumPy, downloading the .HTML files of the reference guides onto your hard disk and linking to these files is recommended. They are available for download at:

<http://docs.scipy.org/doc//> 

For Matplotlib both an online manual as well as a pdf is available at:

<http://matplotlib.sourceforge.net/contents.html/> 

Also check out the Gallery for examples but most important: with the accompanying source code for plotting with Matplotlib:

<http://matplotlib.sourceforge.net/gallery.html/> 

For Pygame, use the online documentation, with the URL:

<http://www.pygame.org/docs//> 

Another useful help option is entering 'python' in your favourite search engine, followed by what you want to do. Since there is a large Python user community, you will easily find answers to your questions as well as example source codes.
