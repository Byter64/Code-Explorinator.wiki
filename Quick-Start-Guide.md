## Installation

Needed Unity version: 2022.2.1

Download the .zip file "com.code.explorinator":

https://github.com/Byter64/Code-Explorinator/tree/master/builds

and extract it. 
Open up your file explorer and place the extracted folder named "com.code.explorinator" in your unity project folder under "Packages". 
Now you are good to go!

## Open the Code Explorinator

Having Unity opened and the Code Explorinator installed, click on "Window" in the Unity menu at the top. You should find the entry "Code Explorinator" there. Click on this entry and the Code Explorinator should open.

## Searching Classes of your project

The menu looks like this:

![](https://github.com/Byter64/Code-Explorinator/tree/master/documentation/Images/CodeExplorinatorMenu.png)

Click on the search bar and enter a part or the full name of a class and press enter. Now, the list will show you the classes that contain your input query. If the **Case Sensitive Search** option is enabled, the capitalization of letters is taken into account for the search. If the **Exact Search** option is enabled, a class is only shown if the query is in this class without other characters in between.

**Double clicking** on one of the classes in the list will make this class a focused class. You can also hold **CTRL** and **single click** on classes. This **selects** them. If you want to **focus** on these, press the *Focus On Selected Classes* button. Or if you want to add the selected classes to the already focused classes, you can press *Add Selected Classes*. Selected classes are shown in _green_ while focused classes are shown in _green_ with an *F* behind




## Other Options

The *Refresh Project* button takes code changes into account. Press this button if you made changes to your code that you want to see in the Code Explorinator.

The *Expand/Collapse All* button expands/collapses all classes at once.

The *Class Depth* slider changes the size of the graph. For example the first image below shows a graph of this project with class depth = 1, and the second image below with class depth = 2:

![](https://github.com/Byter64/Code-Explorinator/tree/master/documentation/Images/Example1And2.png)

The *Method Depth* slider does the same as the Class Depth slider but with methods instead of classes.

## The Graph

Your selected classes will appear in _light blue_ while the rest will appear in _dark blue_. In the method layer your selected methods will appear in _light green_. The more calls a method is away from your selected methods the darker the colour will be in which it appears.

Arrows that lead into nowhere implicate that this class has further references that lie outside the set class depth

## Navigation through the graph

**Clicking and dragging** in empty space moves the view

**Clicking and dragging** a class moves it

**Scrolling** with the mousewheel zooms in/out of the graph

A **click** on a class header or its body expands/collapses the class

A **double click** on the class header or its body makes this class a focused class

A **double click** on a method makes this method a focused method