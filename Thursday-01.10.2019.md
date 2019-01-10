# Continued Pillars of OO

## Inheritance - Parent / Child relationships
- **IS-A** relationships
## Polymorphism - "Many Forms"
- Many forms of a generalization in an inheritance hierarchy
- The generalization = "parent" "super" "base" class

Example: 
```
//Warning: pseudo-code
   Shape s; // base class Shape has an area() method
   s = new Circle(); // subclasses overwrite the area() methods with their own
   s = new Square();

```
- This is polymorphic behavior
- Any overwritten method in the object hierarchy provides polymorphic behavior  

**How do you implement polymorphic behavior?**  
Create a method in a base class and override it in a subclass.  

This supports decoupling: we don't care about the base class, as long as our subclass overrides the proper methods 

- The version of the method that executes is determined at runtime  
- This is important because it provides ultimate flexibility

### Some terms
- compile time: static/statically/static binding (the behaviors are figured out at compile time)  
- run time:     dynamic/dynamically/dynamic binding (the behaviors are figured out at run time)  

Some more example code: When do we make a shape abstract?  
```
public class Shape{
   private String name;
   
   public **abstract** double area(); // Can't compile unless we declare the whole class as abstract
}
```

We want to declare a class as abstract if we don't have enough information to provide an implementation of that class  

**When do we want to have a concrete version of a super class?**  
When we are certain that we want EVERY SINGLE SUBCLASS to inherit some behavior  
- This can be called "fully fleshed out"  

If a method is so important that we don't want any sub classes to change the behavior, declare that method **final**  

- **final** means that method can NOT be overrwritten  

example of final:   
```
public final class MyClass{ //What does final do here??
  
}
```
**THIS IS HOW YOU DISABLE INHERITANCE**
- If you put **final** in the class, it cannot have children!!  

**Good Design Question:** From a design standpoint, do I want anything to ever inherit from this class?  
- Can use final for various methods to provide protection while allowing somethings to be overwritten in the future  

**What is the #1 reason to use inheritance?**  
Code-Reuse.  


***

**What is not Object-Oriented context?**  
- **static** as soon as you start working with static, it is no longer OO
- static means *no instance* of a class, which means its not OO
- static methods in a class do not have access to the *this* reference
- all fields in a class that are **static** will be shared by **ALL** instances  

Heuristics: Inside bits information that apply to the problem at hand that can aide you in a solution to a problem

***

## What are design patterns?  

- They capture Design expertise and are abstracted from existing design examples  (reuse of expertise)
- Each pattern describes a problem that occurs over and over again in the software development field  
- Describes the core solution to the problem in a way that can be reused for many different scenarios

### More specifically
- Common class and method level solutions to common problems in OO design  

### Elements of a design pattern
1) Name  
- Adds to the design vocabulary
- Allows for design at a higher level of abstraction

2) Problem
- Description of a problem and it's context
- Sometimes includes enumeration of typical design flaws
- 
3) Solution
- Elements that make up the design and their relationships
- Includes responsibilities and collaborations

4) Consequences
- Time and space trade-offs  
- Possibly language and implementation concerns  

***
## Classification of Design Patterns (3 Major Categories)
1) Creational Patterns (typically involved with object construction)
- e.g. Factory, Abstract Factory, Builder, Prototype, Singleton
2) Structural Patterns
- e.g. Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy
3) Behavioral Patterns
- e.g. Interpreter, template, chain of responsibility ... etc

***
## Software Architecture Hierarchy
### Layers (from outermost to innermost)
- Global
- Enterprise
- System
- Application
- Macro: Frameworks
- Micro: **Design Patterns live here**
- Objects