5. Write a Program that simulates a telephone that records missed incoming calls.
● Maintain a callers list(HashMap) of 10 people . Choose or extend the most appropriate collection class
and provide the following features.
o Maintain an arrayList of missed calls. Numbers are recalled in the order they arrive. Up to 10 numbers
are recorded. When the eleventh call comes in, it is stored and the oldest call is deleted so that no more
than 10 numbers are ever recorded.
o For each of the missed call, If the name exists in the callers list store the time of the call, telephone
number and the name of the caller. For unlisted numbers, set the name to “private caller”.
After each number display, the user can select
● to delete the call
● to go on to the next missed call, or
● to display the call details (number, caller name and time).
Write a main program to create callers list, missed call list, display the missed call list.


//Phone.java

```java
 class Phone {

        public long number;
        public String name;

        Phone(long number, String name) {
            this.number = number;
            this.name = name;

        }
    }
```




//Mcall.java

```java
public class Mcall extends Phone {
    String time;

    Mcall(long number, String name, String time) {

        super(number, name);
        this.time = time;
    }
    public String toString()
    {
        return "\nName: " + name + "\nPhone No: " + number + "\nTime: " +time;
    }

}
```


//MissedCallDir.java

```java
import java.util.*;

public class MissedCallDir {
    public static void main(String[] args) {

        int count = 1; //either 0 0r 1
        Scanner sc = new Scanner(System.in);
        Calendar c = Calendar.getInstance();
        HashMap<Integer, Phone> myphone = new HashMap<Integer, Phone>();
        myphone.put(1, new Phone(1222333,"PANS"));
        myphone.put(2, new Phone(9666666,"MONI"));
        myphone.put(3, new Phone(8755555,"MEHAA"));
        myphone.put(4, new Phone(9122222,"UZZI"));
        myphone.put(5, new Phone(1222331,"PRIVATE"));
        myphone.put(6, new Phone(1200033,"VASAVI"));
        myphone.put(7, new Phone(1226543,"AISHU"));
        myphone.put(8, new Phone(12761133,"ANI"));
        myphone.put(9, new Phone(1222330,"PRIVATE"));
        myphone.put(10, new Phone(1002333,"SHWE"));



                HashMap mcDir = new HashMap<>();


        while (true) {
            System.out.println("1.Add\n2:Display\n3:delete\n4:exit");
            int ch = sc.nextInt();
            switch (ch) {
                case 1:
                    if (count <= 10) {
                        String name;
                        long number;
                        Random rand = new Random();
                        int num1 = rand.nextInt(10 - 1) + 1;
                        System.out.println(num1);
                        Phone mcall = myphone.get(num1);
                        int H = c.get(Calendar.HOUR);
                        int M = c.get(Calendar.MINUTE);
                        int S = c.get(Calendar.SECOND);
                        String time1 = H + ":" + M + ":" + S;


                        mcDir.put(count, new Mcall(mcall.number,mcall.name, time1));
                        count++;

                    } else {
                        count = 1;

                    }
                    break;
                case 2:
                    Set mcSet = mcDir.entrySet();
                    Iterator itr = mcSet.iterator();
                    while (itr.hasNext()) {
                        Map.Entry<Integer,Mcall> me = (Map.Entry<Integer, Mcall>)itr.next();
                        System.out.println(me.getKey() + ":"+me.getValue());

                    }
                    break;
                case 3:
                    int ch1 = sc.nextInt();
                    mcDir.remove(ch1);
                    break;
                case 4:
                    System.out.println("Exiting Mcall!");
                    System.out.println(0);
                    break;
                    
                default:
                    System.out.println("Invalid option\n");
            }
        }


    }

}
```