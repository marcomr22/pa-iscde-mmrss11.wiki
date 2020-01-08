Welcome to the pt.iscte.pidesco.refactoring wiki!

This wiki is made to help developers use the refactoring component in their own projects. 

**1. About this component**

This component will simplify and help with identification of what could be a good superclass for a specific selection of classes. This plug-in will allow you to use the default code generated or even your own. Using an interface and an extension point.

**2. How to**

Using this component is quite simple. There is a log displayed on the basic interface to guide the user, in case of misusage. 

1. First select a multiple classes in the project browser window.

2. Then press the `Identify` button, which will process the selected classes. 

3. Introduce the desired name of the superclass.

4. Preview any code generator output by pressing the respective `Preview` button.

5. Finally press the `Generate` button to implement the desired code.

**2. Extension Guide**

If you want to implement your own code generator, then you need to connect your plug-in to an extension point which requires a name and also to implement an interface. The interface is open and allows for the using class to receive the desired name for the superclass as well as two lists, one for methods and one for attributes. 
There is [another repository](https://github.com/marcomr22/pa-iscde-mmrss11-ext) that contains an example of this.

**3. Technical Documentation**

The process used to process the classes, has a simple concept. First some classes need to be selected, and using a java parser, the program obtains all the information it needs. Then proceeds to identify of all the classes which have more atributes in common. After that, only the classes that have those attributes in common are taken into account into the next step. Which is selecting the methods in common. From here most of the work is done. The only thing that is left is to generate the superclass. And this can be done by the default code generator provided in this plug-in or by any of the plug-in's connected to the extension point.