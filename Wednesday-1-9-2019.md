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
}

public class Circle extends Shape{
   //Can only access the public getter method and thus properly encapsulates the private field
}
```

