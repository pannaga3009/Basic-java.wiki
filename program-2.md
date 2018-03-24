2. Write a Java Program that does the following related to Inheritance where:
Abstract class Shirt with members size, price and color, constructors and abstract methods getColor() and
putColor().
Inherit the Shirt class to obtain 2 classes : final class “PullOver” (with members has_hood, has_stripes) and class “FormalShirt”( with members has_full_sleeve, has_stripes).
Create class „PartyWear‟(with member brand) which is a sub-class of “FormalShirt” and demonstrate the use of super keyword to initialize data members of “PartyWear”.
Use packages and inheritance.


*Abstract class

```java
package com.company; //package name 


public  abstract class Shirt {
    public int mem_size;
    public float price;
    public String color ;

    Shirt(){
          price = 1150;
          mem_size = 39;
          color = "Blue";
          System.out.println("price = "+price);
          System.out.println("size = "+mem_size);
          System.out.println("color = "+color);
    }


    public String getColor() {
        return color ;
    }

    public void setColor(String color) {
        this.color = color ;
    }

}
 class Pullover extends Shirt {

    public boolean has_hood;
    public boolean has_stripes;

//add functions if needed

}
 class Formalshirt extends Shirt {
 
 public boolean has_full_sleeves;
 public boolean has_stripes = true;

    Formalshirt(){
    System.out.print("has stripes : \t" +has_stripes);
    System.out.print("\n has_full_sleeves : \t" + has_full_sleeves);
}
//add functions if needed

}
```
Subclass

```java

package com.company;


public class Partywear extends com.company.Formalshirt {

    private String brand;

     Partywear(){

        super();

    }


}

```
*Main class

```java
package com.company;

public class Main {

    public static void main(String[] args) {
        com.company.Shirt obj; //package name.Class name
        obj = new com.company.Partywear();
    }
}

```
