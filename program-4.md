Write a Java Program that does the following related to Packages and Interfaces , Exception Handling: Create an interface Student which gets the name and branch of a student.
Create a package called „StudentPackage‟ which has a user-defined class RegisterStudent.
If a student registers above 30 credits for the semester, the method should throw a user-defined exception called „CreditLimit‟ and display an appropriate message.
Create another package called „ResultPackage‟ which displays the grade for the subject registered for particular semester and the SGPA .If the SGPA is in invalid format throw NumberFormatException also if SGPA is above 10 then throws an InvalidSGPA user-defined exception.
In the StudentPackage , collect the marks of all the subjects in 4 semesters and calculate SGPA and CGPA.


Interface to get the details 

```java
package StudentPackage;
import java.util.Scanner;

public  interface Student {
    public void getnames();
    public void getbranch();
}
```

//Details.java
```java
class Details implements Student {
    String name;
    String branch;
    Scanner input = new Scanner(System.in);


    public void getnames() {
        System.out.println("Enter the name of the student");
        name = input.next();
    }

    public void getbranch() {
        System.out.println("Enter the branch");
        branch = input.next();
    }
}
```

Student package

```java

package Studentpackage;
import java.util.Scanner;



public class RegisterStudent extends Exception implements Student {
  /**
	 * 
	 */
	private static final long serialVersionUID = 1L;
private static Scanner console;

public static void main(String[] args)
  {
   

      double credit1;
      double credit2;
      double credit3;
      double credit4;
      double totalCredits=0;
    
      Student obj = new Details();
      obj.getnames();
      obj.getbranch();
      console = new Scanner (System.in);
    System.out.println("Please enter the number of credits of the subject 1 (A number)");
    credit1 = console.nextDouble();
    System.out.println("Please enter the number of credits of the subject 2 (A number)");
    credit2 = console.nextDouble();
    System.out.println("Please enter the number of credits of the subject 3 (A number)");
    credit3 = console.nextDouble();
    System.out.println("Please enter the number of credits of the subject 4 (A number)");
    credit4 = console.nextDouble();


    totalCredits = credit1+credit2+credit3+credit4;
    System.out.println("total credits registered is "+totalCredits);
      try{
    	 boolean b;
		if( b = totalCredits > 30)
    	 {
          throw new RegisterStudent();
    	 }
      }catch(RegisterStudent e)
      {
          System.out.println("Should not exceed 30 credits - Creditlimit");
          System.out.println(e);
      }





  }

@Override
public void getnames() {
	// TODO Auto-generated method stub
	
}

@Override
public void getbranch() {
	// TODO Auto-generated method stub
	
}
}

```
Resultspackage

```java
package StudentPackage.Resultpackage;

import java.util.Scanner;

public class Results extends Exception {
    public static void main(String args[]) {


        String grade = "";
        double marks1;
        double marks2;
        double marks3;
        double marks4;
        double marks5;
        double marks6;
        double gvalue = 0;
        double credit1 = 0;
        double credit2 = 0;
        double credit3 = 0;
        double credit4 = 0;
        double totalCredits = 0;
        double totPtsClass1 = 0;
        double totPtsClass2 = 0;
        double totPtsClass3 = 0;
        double totPtsClass4 = 0;
        double totPts = 0;
        double gpa;
        double cgpa;

        Scanner console = new Scanner(System.in);
   
        System.out.println("================================================================");
        System.out.println("Please enter the number of credits of the subject 1 (A number)");
        credit1 = console.nextDouble();
        System.out.println("Please enter the number of credits of the subject 2 (A number)");
        credit2 = console.nextDouble();
        System.out.println("Please enter the number of credits of the subject 3 (A number)");
        credit3 = console.nextDouble();
        System.out.println("Please enter the number of credits of the subject 4 (A number)");
        credit4 = console.nextDouble();
        System.out.println("================================================================");
        
        System.out.println("enter marks1");
        marks1 = console.nextDouble();

        if (marks1 > 90 && marks1 <= 100) {
            System.out.println("S");
            gvalue = 4.0;
        } else if (marks1 > 75 && marks1 <= 90) {
            System.out.println("A");
            gvalue = 3.5;
        } else if (marks1 > 45 && marks1 <= 75) {
            System.out.println("B");
            gvalue = 2.0;
        } else {
            System.out.println("C");
            gvalue = 1.5;
        }

        totPtsClass1 = gvalue * credit1;


        System.out.println("enter marks2");
        marks2 = console.nextDouble();

        if (marks2 > 90 && marks2 <= 100) {
            System.out.println("S");
            gvalue = 4.0;
        } else if (marks2 > 75 && marks2 <= 90) {
            System.out.println("A");
            gvalue = 3.5;
        } else if (marks2 > 45 && marks2 <= 75) {
            System.out.println("B");
            gvalue = 2.0;
        } else {
            System.out.println("C");
            gvalue = 1.5;
        }

        totPtsClass2 = gvalue * credit2;

        System.out.println("enter marks3");
        marks3 = console.nextDouble();

        if (marks3 > 90 && marks3 <= 100) {
            System.out.println("S");
            gvalue = 4.0;
        } else if (marks3 > 75 && marks3 <= 90) {
            System.out.println("A");
            gvalue = 3.5;
        } else if (marks3 > 45 && marks3 <= 75) {
            System.out.println("B");
            gvalue = 2.0;
        } else {
            System.out.println("C");
            gvalue = 1.5;
        }

        totPtsClass3 = gvalue * credit3;

        System.out.println("enter marks4");
        marks4 = console.nextDouble();

        if (marks4 > 90 && marks4 <= 100) {
            System.out.println("S");
            gvalue = 4.0;
        } else if (marks4 > 75 && marks4 <= 90) {
            System.out.println("A");
            gvalue = 3.5;
        } else if (marks4 > 45 && marks4 <= 75) {
            System.out.println("B");
            gvalue = 2.0;
        } else {
            System.out.println("C");
            gvalue = 1.5;
        }

        totPtsClass4 = gvalue * credit4;

        totPts = totPtsClass1 + totPtsClass2 + totPtsClass3 + totPtsClass4;
        totalCredits = credit1 + credit2 + credit3 + credit4;
        gpa = totPts / totalCredits;

        System.out.printf("Your GPA is: %.2f\n", +gpa);

        try {
            boolean b = gpa > 5;
            throw new Results();
        } catch (Results e) {
            System.out.println("only for 5 gpa");
            System.out.println(e);
        }
            try {
                throw new NumberFormatException();
            } catch (NumberFormatException e) {
                System.out.println("You've entered non-integer number");
                System.out.println("This caused " + e);
            }
        }

    }




```

