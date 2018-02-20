1. Create a class called account with the data members(Accno – integer, name String, Phone_No: integer, balance_amt:float), and following methods :
a. Parameterized constructor to initialize the data members
b. Deposit() method which takes the amount to be deposited in to his/her account and do the calculation.
c. Withdraw() method which gets the amount to be withdrawn from his/her account.
Print the appropriate results.
Write a main method to read account details of „n‟ employees from the user. If the amount in an employee account is less than 10000, display it.

```java

import java.util.Scanner;

 class Account
{
	int Accno;
	public String name;
	public long pno;
	public float balance;
	Scanner input = new Scanner(System.in);

        Account()
	{
	System.out.println("enter the account no");
	Accno = input.nextInt();
	System.out.println("enter the name");
	String name = input.next();
	System.out.println("enter phone no");
	pno = input.nextLong();
	System.out.println("enter the intial balance");
	balance = input.nextFloat();
	
	}

	void display()
	{
	System.out.println("----------------");
	System.out.println("accno :"+Accno);
	System.out.println("name :"+name);
	System.out.println("phone no :"+pno);
	System.out.println("----------------");
	}
	void withdraw(float amount)
	{
	
	if (balance < 10000)
      {
	System.out.println("The balance is less than 10000");
      }
	
	System.out.println("enter the amount to be withdrawn");
	amount = input.nextFloat();
	 if (amount < balance)
	{
	balance = balance - amount;
	System.out.println("available balance after withdraw : "+balance);
	}
	else{
	System.out.println("insufficient funds");
     }
   }
  	void deposit(float amount)
    {
	System.out.println("Enter Amount to be Deposited:");
        amount = input.nextFloat();
        balance = balance+amount;
        System.out.println("Deposited! Account Balance is "+balance);
    	}
     }

public class Bank {

public static void main(String[] args)
{
	float balance;
	Account obj = new Account();
	obj.display();
	obj.withdraw(0000);
	obj.deposit(0000);
}
}








	

















```