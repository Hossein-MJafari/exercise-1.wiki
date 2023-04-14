# **First exercise**

## Overview

This project is a Python implementation of an animal class hierarchy that demonstrates the core concepts of Object-Oriented Programming (OOP) in Python. The project contains a base Animal class and several subclasses representing different types, such as Mammals, Birds, and Fish.

The Animal class defines common attributes and behaviors for all animals, such as their name, age, weight, and height. The subclasses inherit these attributes and behaviors from the base class and also define their own unique attributes and behaviors. For example, the Bird class defines a fly method that allows birds to fly, while the Fish class defines a swimming method that allows fish to swim, instead of the common move method in the Animal class.

We also used both aggregation and composition to model the relationships between classes like Animal, Habitat, and Food.

* We used _**composition**_ to model an animal's and its habitat's relationship. Each Animal object has a reference to a Habitat object that represents its natural environment. This allows us to model the fact that animals live in specific habitats.

* In our project, we used _**aggregation**_ to model the relationship between an Animal and its Food. Each Animal object contains a list of Food objects that represent its diet. The Animal class is not responsible for creating and destroying these Food objects; because Food objects can exist in the Habitat, without any problem and other animals can also access those foods.

## The Class Diagram

UML class diagram provides a visual representation of the Animal class hierarchy and its subclasses. The diagram shows the relationships between the classes and their attributes and methods.

In the diagram, each class is represented by a rectangle with three compartments. The top compartment contains the name of the class, the middle compartment contains the attributes of the class, and the bottom compartment contains the methods of the class.

The Animal class is the base class in the hierarchy and is shown at the top of the diagram. The subclasses, such as Mammals, Birds, and Fish, are shown below the Animal class and are connected to it by a line with an arrowhead pointing toward the base class. This represents inheritance, where the subclasses inherit attributes and methods from the base class.
In a UML class diagram, both aggregation and composition are represented by a diamond shape on the end of an association line between two classes. The diamond shape is attached to the class that represents the whole in the “has-a” relationship. Aggregation is represented by an empty diamond shape while Composition is represented by a filled diamond shape.

### The .drawio file for the class diagram

In this project, I used an [extension](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio) for VS Code that allowed me to create UML class diagrams with ease in VS Code. So, in order to see the differences in commits, you will have to install that extension.