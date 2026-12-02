# Part I: Getting started
i. Introduction
    - purpose of course
    - set-up of the course
    - AI in this course?
    - course materials

ii. Getting started with Python
    - What is Python?
    - Installation
    - Working environments
        - Working locally: (i)Python, the editor, and the file system
            - Choosing an editor: VS Code, IDLE, and others
        - WebLab: working in an interactive environment
        - Jupyter Notebooks
    - Sneak preview: Test your installation and try Python
    - Getting around: integrated and online sources of documentation

# Part II: Programming fundamentals
1. Variable assignment, expressions and types
    - Assignment and implicit type declaration
    - Expressions
    - Basic scalar types
        - Float: variable type for floating point values
        - Int: Variable type for whole numbers
        - Bool: Variable type for logical true/false values
    - Number operations in Python
    - Complex numbers
    - Storing multiple values together: collection types
        - Strings: Sequence of characters for textual data
        - Lists: An ordered collection of items
        - Tuples: An immutable list
        - Dictionaries: Key-value map collection
        - Sets: Unordered collection of unique elements
    - Explicit type conversion
    - Mutable and immutable types
    - Some useful built-in functions
    - Useful methods of collection types

2. Flow control: building logic and automating repetition
    - Evaluating conditions: the if-statement
    - Logical operators and expressions
    - Fixed-length iteration: the for-loop
        - Using the range() function
        - Iterating directly over collections
    - Condition-controlled iteration: the while-loop
        - Different ways to use a while-loop
    - Controlling a loop: break and continue
    - Nesting flow control blocks
    - (Optional) More flow control tools
        - Else-clauses on loops
        - Match: Compare an expression to multiple patterns
        - Itertools: advanced methods for efficient looping

3. Dealing with input and output
    - Presenting data to the user: the print statement
        - Using print
        - Formatting your output
    - Getting information from the user: the input statement
        - Using input
        - Ensuring the correct type
    - File input and output
        - Opening and closing files
        - Easy opening and closing: the with statement
        - Reading data from the file object
            - Iteratively reading data
            - If you need more control
            - A full example: reading a formatted file
        - Writing to files

4. Defining your own functions and working in multiple files
    - Defining a function: The def statement
        - Accepting arguments in your function
        - Providing default values
        - Passing arguments by order or by name
        - Returning data from your function
    - Variable names: Arguments and return variables
    - Returning a result by updating an argument
    - Managing a project: working in multiple files

5. Extending Python: using modules
    - The import statement
        - importing from a module
        - renaming imports within the import expression
    - Useful modules that come with Python
        - Math functions in Python: the math module
        - Working with stochastic distributions: the random module
        - Working with the filesystem: the pathlib module
        - ...
    - Exploring other modules

6. Object-Oriented Programming
    - Types and instances
    - Functions and methods
    - Creating your own types: The class statement
        - The constructor: storing data for each instance
        - Methods: adding functionality to your type
    - Implementing operator behaviour for your type
    - Static and class methods
    - Inheritance and polymorphism

7. From problem to solution: code design and algorithmic thinking
    - Breaking down the problem
    - Visualising the algorithm
    - From design to program outline
    - From outline to implementation
    - Iterating on your design
    - What if you get stuck?

# Part III: Programming workflows
8. Making your code readable and reusable
    - Different ways to document your code
    - Code design and reusability
    - Working with virtual environments
9. Diagnostics: finding and fixing errors in your code
    - The naive way: using print and the interpreter output
        - Using print to narrow down the location of the bug
        - Understanding error tracebacks
    - Batteries included: working with the Python debugger
    - Making your code robust: exception handling
10. Testing your code
    - ...
11. Version control
    - ...
12. Collaborative software development


# Part IV: Scientific Computing
13. Data visualisation in Python
    - The default library: matplotlib
    - Starting with the basics: plotting a 2D-graph
    - Multiple plots and setting their scaling: subplot and axis
    - Interactive plots
    - 3D and contour plots
    - Plotting on a map
    - Overview of essential pyplot functions
    - Other visualisation modules

14. Numerical integration
    - Euler's method
    - Adding dimensions and the atan2 function
    - Other integration methods

15. NumPy and SciPy: Scientific programming with arrays and matrices
    - Arrays
        - Creating NumPy arrays
        - Indexing and slicing NumPy arrays
    - Logical expressions using arrays
    - Speeding it up: Vectorising your code with NumPy
    - Matrix operations: Linear algebra with NumPy
    - Genfromtxt: Easy data-file reading using NumPy
    - SciPy: a toolbox for scientists and engineers
        - SciPy example: Polynomial fit on noisy data

16. Working with data: beyond the basics
    - Tabular data: CSV files
        - Doing it yourself 
        - Doing it with a library 
    -  Tabular data: Excel spreadsheets 
        - Openpyxl: Reading and writing directly to XLSX Excel files 
        - Xlrd and xlwt: Reading and writing the old .xls format 
        - Reading and writing Excel files with Pandas 
    -  Hierarchical data: JSON files 
    -  Hierarchical data: XML files 
    -  Binary data: MATLAB mat files 
    -  Binary data: PDF files 
    -  Binary data: Any binary file

17. Jupyter: working with notebooks

# Part V: Advanced concepts and other applications
18. Pygame: Animation, visualisation and controls
    - The basics: importing and initialising
    - Setting up the Pygame window
    - Surfaces and Rectangles
    - Bitmaps and images
    - Drawing shapes and lines
    - When your drawing is ready: flipping the display
    - Timing and the game loop
        - Method 1: Fixed time-step
        - Method 2: Variable time-step
        - The termination condition of the game loop
    - Processing inputs: Keyboard, mouse, and other events
    - Overview of basic Pygame functions

19. Graphical User Interface building in Python
    - TkInter
    - PyQt
    - wxPython 
    - PyGtk 

20. Cloud computing

21. Programming with AI

22. Creating self-contained distributions of your program

23. Beyond the course: Exploring applications of Python

# Appendices
A. Answers to exercises

B. AE12-PDS cheat sheet