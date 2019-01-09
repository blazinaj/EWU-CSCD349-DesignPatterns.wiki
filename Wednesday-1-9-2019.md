# Continued Discussion on Pillars of OO:  
1) Abstraction
2) Encapsulation
3) Inheritance
- Inheritance is a white box approach to building a new class from an existing class
- NOTE: We need to know implementation details of another class! (bad)
- The new class has access to any methods and fields in the existing class that are `public` or `protected`
- This is a parent-child relationship where the new class is the child class.  
-- The child can represent a more specific version of the parent class.  
-- Think of a shape hierarchy  

***
## IS-A Relationships  
**Inheritance is characterized as an "IS-A" relationship.**  
-> Circle "IS-A" shape  
-> Human "IS-A" mammal  
-> Mammal "IS-A" human? No! Not necessarily  
-> Stu "IS-A" ??  

What is inherited from the parent class?  
**EVERYTHING**  

What can be accessed from the parent class?  
**`Public` and `Protected` content**

example:
```
public abstract class Shape{
   private String name;
   public String getName(){
      return this.name;
   }
   
   protected Shape(String name){
      this.name = name;
   }
}

public class Circle extends Shape{
   //Can only access the public getter method 
   //for name and thus properly encapsulates the private field
   
   private double radius;
   private Point center;

   public Circle(double radius, Point center){
      // If we don't explicitly call the super constructor the compile will try
      // to call the default constructor for the parent class
      // since the parent has no default constructor == compiler error

      super("Circle"); //sets parent `name` field
      setRadius(radius); // **GOOD DESIGN:** use set methods to scrub and ensure valid state!!!!
      setPoint(center);
   }
}
```

**The proper place to initialize a field is in the constructor for the class that owns it**

- From a design standpoint, make the constructor `Protected` if it's to be consumed by subclasses  
- Note: If you don't call the super constructor from a child class it will try to call the default  
        constructor for the parent class, if there is none == compiler error.


Student Question: When is it better to use inheritance?  
Tom: Lets say you have a `UniversityCourse` that uses `LinkedList`. Is everything in `LinkedList` needed
     for the `UniveristyCourse` class?  
     **UniversityCourse IS-A LinkedList?? No.**  
     This would be code smell (refused request/liskov substitution principle) //wiki note: check spelling//