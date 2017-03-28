## CSC105 Individual Greenfoot Java Questions ## 
1. Why is Java called the “Platform Independent Programming Language”?
 - Because every program that is written by Java can be run on every platform despite their difference.

2. What is the difference between JDK and JRE?
 - JRE is the place where Java program can be executed on, while JDK is the place where java can be both developed, complied, and executed on.

3. What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?
 - There are a total of 8 types of primitive data in Java, there are byte, short, int, long, float, double, boolean, and char. The autoboxing is the auto-conersion made in Java when compiling, for example, it will convert int to Integer, and convert double to Double, and unboxing is the opposite of autoboxing.

4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?
 - The "static" keyword means that the methods and variables inside the class can be accessed and can't be override.

5. Why can’t you access “non-static variables” in the “static” context?
 - Because the compiler can't compile variable that have yet to be create, and are not used with any instace.

6. What is a constructor? What does a “default constructor” look like?
 - The constructor is a method that can be used to call a variable, each and every classs will have atleast one constructor, if user does not create it, the Java will creates a default constructor for user.
 - The default constructor will look like this:
   public ClassName(){

   }
   This constructor have no implemented variable in it.

7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?
 - s1 and s2 are declared on different instance. 

8. What is the difference between the “==” operator and the “equals” method?
 - "==" is used to compare and determine whether 2 object references are the same or not, while "equals" are used to compare and determine if two string have the same value or not.

9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?
 - String is unchangeable while the other two are changeable, StringBuilder is also better than StringBuffer to be used when run in single thread. 

10. What is the difference between the “final” keyword and the “finally” keyword?
 - 'final' is used in class, method, or variable, every class, method, or variable that used 'final' can't be change.
 - 'finally' is used to executed a code that user don't want to get exception no matter what they do. 

11. What are Java’s “enum” classes?
 - "enum" is the class that contained a data that got restricted within a certain range.

12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?
 - The basic interfaces of JCF are:
   1. java.util.Set
   2. java.util.SortedSet
   3. java.util.NavigableSet
   4. java.util.Queue
   5. java.util.concurrent.BlockingQueue
   6. java.util.concurrent.TransferQueue
   7. java.util.Deque
   8. java.util.concurrent.BlockingDeque