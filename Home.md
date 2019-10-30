# Welcome to the JPlotter wiki!
JPlotter is a 2D scientific plotting library for Java which can be used to create interactive visualizations within the well known _AWT/Swing_ GUI environment. 
Under the hood it is using OpenGL through the _Lightweight Java Game Library_ ([LWJGL3](https://github.com/LWJGL/lwjgl3)) allowing for highly efficient plotting of large sets of graphic elements.
In this wiki you will find various resources explaing concepts of JPlotter and how to use it in order to create nice visualizations.

## JPlotter's Spirit
To express something visually we have a certain geometric language that we can speak and the alphabet of that language consists of a few geometric objects, the main building blocks for visualization so to say.
I'm going to be a bit bold about this and claim that these objects are **points** (or rather representations of that 1 dimensional object), **lines** and **area** (such as filled polygons).

A scatter plot for example consists of points, a line chart of lines, and a tree map of areas.
Of course these objects are not mutually exclusive but can be combined and used for creating all kinds of plots.
To maintain the freedom to build custom plots by using this alphabet, JPlotter does not offer classes like _ScatterPlot_, _XYLineGraph_, _ContourPlot_ or _Histogram_. 
Such classes would quickly start being inadequate or not customizable enough for your needs, so instead JPlotter offers you a **canvas** or **coordinate system** for you to place your points, lines and areas to your liking.

Of course this takes away the convenience of quickly plotting some data in a standard chart of your choice, but that is not what JPlotter is intended for.
JPlotter is for you if you want to build custom plots or interactive visualization tools, and for this purpose it exposes a more general API.
Still a standard plotting library could be build using JPlotter, it would just be the next level of abstraction.