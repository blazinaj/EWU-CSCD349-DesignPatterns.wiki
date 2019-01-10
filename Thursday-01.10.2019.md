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
