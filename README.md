# Java OOPS Lab Exam -- 38 Questions with Programs

**How to use:** Each program is independent. Save and run one program at
a time. If your compiler requires the public class name to match the
filename, save the file using that public class name.

------------------------------------------------------------------------

# Part 1: Class, Object and Methods

## 1. Student class -- initialize using a method

``` java
class Student {
    String name;
    int roll;
    double marks;

    void setData(String n, int r, double m) {
        name = n;
        roll = r;
        marks = m;
    }

    void display() {
        System.out.println("Name: " + name);
        System.out.println("Roll: " + roll);
        System.out.println("Marks: " + marks);
    }
}

class Main {
    public static void main(String[] args) {
        Student s = new Student();
        s.setData("Subham", 5, 92.5);
        s.display();
    }
}
```

## 2. Rectangle -- area and perimeter

``` java
class Rectangle {
    double length, breadth;

    void setData(double l, double b) {
        length = l;
        breadth = b;
    }

    double area() {
        return length * breadth;
    }

    double perimeter() {
        return 2 * (length + breadth);
    }
}

class Main {
    public static void main(String[] args) {
        Rectangle r = new Rectangle();
        r.setData(10, 5);

        System.out.println("Area: " + r.area());
        System.out.println("Perimeter: " + r.perimeter());
    }
}
```

## 3. Reference variables -- assigning one reference to another

``` java
class Student {
    int marks;
}

class Main {
    public static void main(String[] args) {
        Student ob1 = new Student();
        ob1.marks = 100;

        Student ob2 = new Student();
        ob2.marks = 200;

        ob2 = ob1;       // Both references now refer to the same object.
        ob2.marks = 500;

        System.out.println(ob1.marks); // 500
        System.out.println(ob2.marks); // 500
    }
}
```

## 4. Method overloading -- number, type and order of arguments

``` java
class Calculator {
    void show(int a) {
        System.out.println("One argument: " + a);
    }

    void show(int a, int b) {
        System.out.println("Two arguments: " + (a + b));
    }

    void show(double a) {
        System.out.println("Double argument: " + a);
    }

    void show(int a, double b) {
        System.out.println("int, double: " + a + " " + b);
    }

    void show(double a, int b) {
        System.out.println("double, int: " + a + " " + b);
    }
}

class Main {
    public static void main(String[] args) {
        Calculator c = new Calculator();

        c.show(10);          // Number of arguments
        c.show(10, 20);      // Number of arguments
        c.show(5.5);         // Type of argument
        c.show(10, 5.5);     // Order of argument types
        c.show(5.5, 10);     // Order of argument types
    }
}
```

## 5. Use of `this` keyword

``` java
class Student {
    private int roll;

    Student(int roll) {
        this.roll = roll; // Current object's instance variable
    }

    void display() {
        System.out.println("Roll: " + this.roll);
    }
}

class Main {
    public static void main(String[] args) {
        Student s = new Student(10);
        s.display();
    }
}
```

## 6. Passing an object to a method and modifying its data

``` java
class Student {
    int marks;
}

class Main {
    static void update(Student s) {
        s.marks = 95;
    }

    public static void main(String[] args) {
        Student ob = new Student();
        ob.marks = 70;

        update(ob);
        System.out.println("Updated marks: " + ob.marks);
    }
}
```

------------------------------------------------------------------------

# Part 2: Constructors

## 7. Complex class -- default, parameterized and copy constructors

``` java
class Complex {
    int real, imaginary;

    Complex() {
        real = 0;
        imaginary = 0;
    }

    Complex(int r, int i) {
        real = r;
        imaginary = i;
    }

    Complex(Complex obj) { // User-defined copy constructor
        real = obj.real;
        imaginary = obj.imaginary;
    }

    void display() {
        System.out.println(real + " + i" + imaginary);
    }
}

class Main {
    public static void main(String[] args) {
        Complex c1 = new Complex();
        Complex c2 = new Complex(5, 7);
        Complex c3 = new Complex(c2);

        c1.display();
        c2.display();
        c3.display();
    }
}
```

## 8. Fraction class -- constructor overloading

``` java
class Fraction {
    int numerator, denominator;

    Fraction() {
        numerator = 0;
        denominator = 1;
    }

    Fraction(int n) {
        numerator = n;
        denominator = 1;
    }

    Fraction(int n, int d) {
        numerator = n;
        denominator = d;
    }

    void display() {
        System.out.println(numerator + "/" + denominator);
    }
}

class Main {
    public static void main(String[] args) {
        Fraction f1 = new Fraction();
        Fraction f2 = new Fraction(10);
        Fraction f3 = new Fraction(5, 6);

        f1.display();
        f2.display();
        f3.display();
    }
}
```

## 9. Constructor chaining using `this()`

``` java
class Student {
    int roll;
    String name;

    Student() {
        this(0, "Unknown"); // Calls the two-argument constructor
        System.out.println("Default constructor");
    }

    Student(int r, String n) {
        roll = r;
        name = n;
        System.out.println("Parameterized constructor");
    }

    void display() {
        System.out.println(roll + " " + name);
    }
}

class Main {
    public static void main(String[] args) {
        Student s = new Student();
        s.display();
    }
}
```

## 10. Student -- parameterized constructor

``` java
class Student {
    String name;
    int roll;
    double marks;

    Student(String n, int r, double m) {
        name = n;
        roll = r;
        marks = m;
    }

    void display() {
        System.out.println(name + " " + roll + " " + marks);
    }
}

class Main {
    public static void main(String[] args) {
        Student s = new Student("Subham", 5, 90.5);
        s.display();
    }
}
```

## 11. Singleton design pattern -- private constructor

``` java
class Singleton {
    private static Singleton obj;

    private Singleton() {
        System.out.println("Object created");
    }

    public static Singleton getInstance() {
        if (obj == null) {
            obj = new Singleton();
        }
        return obj;
    }

    void display() {
        System.out.println("Singleton object");
    }
}

class Main {
    public static void main(String[] args) {
        Singleton s1 = Singleton.getInstance();
        Singleton s2 = Singleton.getInstance();

        s1.display();
        System.out.println(s1 == s2); // true
    }
}
```

------------------------------------------------------------------------

# Part 3: Inheritance and Polymorphism

## 12. Animal, Dog and Cat -- method overriding

``` java
class Animal {
    void sound() {
        System.out.println("Animal makes a sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

class Cat extends Animal {
    @Override
    void sound() {
        System.out.println("Cat meows");
    }
}

class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        Cat c = new Cat();

        d.sound();
        c.sound();
    }
}
```

## 13. Multilevel inheritance

``` java
class A {
    void showA() {
        System.out.println("Class A");
    }
}

class B extends A {
    void showB() {
        System.out.println("Class B");
    }
}

class C extends B {
    void showC() {
        System.out.println("Class C");
    }
}

class Main {
    public static void main(String[] args) {
        C obj = new C();
        obj.showA();
        obj.showB();
        obj.showC();
    }
}
```

## 14. Hierarchical inheritance

``` java
class Animal {
    void eat() {
        System.out.println("Animal eats");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Dog barks");
    }
}

class Cat extends Animal {
    void meow() {
        System.out.println("Cat meows");
    }
}

class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        d.eat();
        d.bark();

        Cat c = new Cat();
        c.eat();
        c.meow();
    }
}
```

## 15. Person and Employee -- use of `super()`

``` java
class Person {
    String name;
    int age;

    Person(String n, int a) {
        name = n;
        age = a;
    }
}

class Employee extends Person {
    int id;

    Employee(String n, int a, int id) {
        super(n, a); // Calls parent constructor
        this.id = id;
    }

    void display() {
        System.out.println(name + " " + age + " " + id);
    }
}

class Main {
    public static void main(String[] args) {
        Employee e = new Employee("Subham", 21, 101);
        e.display();
    }
}
```

## 16. Method overloading and overriding

``` java
class Parent {
    // Overloading: same method name, different parameters
    void show(int a) {
        System.out.println("Parent int: " + a);
    }

    void show(double a) {
        System.out.println("Parent double: " + a);
    }

    // This method can be overridden
    void display() {
        System.out.println("Parent display");
    }
}

class Child extends Parent {
    @Override
    void display() {
        System.out.println("Child display");
    }
}

class Main {
    public static void main(String[] args) {
        Child c = new Child();

        c.show(10);       // Overloading
        c.show(5.5);      // Overloading
        c.display();      // Overriding
    }
}
```

## 17. Runtime polymorphism -- parent reference, child objects

``` java
class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

class Cat extends Animal {
    @Override
    void sound() {
        System.out.println("Cat meows");
    }
}

class Main {
    public static void main(String[] args) {
        Animal a;

        a = new Dog();
        a.sound();

        a = new Cat();
        a.sound();
    }
}
```

## 18. `super` -- parent variable, method and constructor

``` java
class Parent {
    int value = 10;

    Parent() {
        System.out.println("Parent constructor");
    }

    void show() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {
    int value = 20;

    Child() {
        super(); // Calls parent constructor
    }

    void display() {
        System.out.println(super.value); // Parent variable
        super.show();                    // Parent method
        System.out.println(value);       // Child variable
    }
}

class Main {
    public static void main(String[] args) {
        Child c = new Child();
        c.display();
    }
}
```

------------------------------------------------------------------------

# Part 4: Abstract Class and Interface

## 19. Abstract Shape -- Circle and Rectangle

``` java
abstract class Shape {
    abstract double area();
}

class Circle extends Shape {
    double radius;

    Circle(double r) {
        radius = r;
    }

    double area() {
        return 3.14 * radius * radius;
    }
}

class Rectangle extends Shape {
    double length, breadth;

    Rectangle(double l, double b) {
        length = l;
        breadth = b;
    }

    double area() {
        return length * breadth;
    }
}

class Main {
    public static void main(String[] args) {
        Shape s1 = new Circle(5);
        Shape s2 = new Rectangle(10, 4);

        System.out.println("Circle area: " + s1.area());
        System.out.println("Rectangle area: " + s2.area());
    }
}
```

## 20. Abstract Person -- Student and Employee

``` java
abstract class Person {
    protected String name;
    protected int age;

    Person(String n, int a) {
        name = n;
        age = a;
    }

    abstract void display();
}

class Student extends Person {
    int roll;

    Student(String n, int a, int r) {
        super(n, a);
        roll = r;
    }

    void display() {
        System.out.println("Student: " + name + " " + age + " " + roll);
    }
}

class Employee extends Person {
    int id;

    Employee(String n, int a, int i) {
        super(n, a);
        id = i;
    }

    void display() {
        System.out.println("Employee: " + name + " " + age + " " + id);
    }
}

class Main {
    public static void main(String[] args) {
        Person p1 = new Student("Amit", 20, 5);
        Person p2 = new Employee("Ravi", 25, 101);

        p1.display();
        p2.display();
    }
}
```

## 21. Two interfaces -- Printable and Showable

``` java
interface Printable {
    void print();
}

interface Showable {
    void show();
}

class Demo implements Printable, Showable {
    public void print() {
        System.out.println("Printing...");
    }

    public void show() {
        System.out.println("Showing...");
    }
}

class Main {
    public static void main(String[] args) {
        Demo d = new Demo();
        d.print();
        d.show();
    }
}
```

## 22. Multiple inheritance using interfaces

``` java
interface A {
    void showA();
}

interface B {
    void showB();
}

class C implements A, B {
    public void showA() {
        System.out.println("Interface A");
    }

    public void showB() {
        System.out.println("Interface B");
    }
}

class Main {
    public static void main(String[] args) {
        C obj = new C();
        obj.showA();
        obj.showB();
    }
}
```

## 23. Interface with abstract, default and static methods

``` java
interface Vehicle {
    void start(); // public abstract by default

    default void stop() {
        System.out.println("Vehicle stopped");
    }

    static void display() {
        System.out.println("Vehicle interface");
    }
}

class Car implements Vehicle {
    public void start() {
        System.out.println("Car started");
    }
}

class Main {
    public static void main(String[] args) {
        Car c = new Car();
        c.start();
        c.stop();

        Vehicle.display(); // Static interface method called using interface name
    }
}
```

## 24. Ambiguity in default methods of two interfaces

``` java
interface A {
    default void show() {
        System.out.println("Interface A");
    }
}

interface B {
    default void show() {
        System.out.println("Interface B");
    }
}

class Demo implements A, B {
    @Override
    public void show() {
        A.super.show();
        B.super.show();
        System.out.println("Class Demo");
    }
}

class Main {
    public static void main(String[] args) {
        Demo d = new Demo();
        d.show();
    }
}
```

------------------------------------------------------------------------

# Part 5: Exception Handling

## 25. Handle ArithmeticException

``` java
class Main {
    public static void main(String[] args) {
        int a = 10, b = 0;

        try {
            int result = a / b;
            System.out.println(result);
        } catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero");
        }
    }
}
```

## 26. Handle ArrayIndexOutOfBoundsException

``` java
class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30};

        try {
            System.out.println(arr[5]);
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Array index is out of bounds");
        }
    }
}
```

## 27. Multiple catch blocks

``` java
class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30};

        try {
            int result = 10 / 0;
            System.out.println(arr[5]);
        } catch (ArithmeticException e) {
            System.out.println("Arithmetic exception");
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Array index exception");
        } catch (Exception e) {
            System.out.println("Some other exception");
        }
    }
}
```

**Note:** Only the first exception thrown in the `try` block is handled;
after that, the remaining statements in that `try` block are skipped.

## 28. Demonstrate `finally`

``` java
class Main {
    public static void main(String[] args) {
        try {
            int result = 10 / 2;
            System.out.println("Result: " + result);
        } catch (ArithmeticException e) {
            System.out.println("Arithmetic exception");
        } finally {
            System.out.println("Finally block always executes");
        }
    }
}
```

## 29. Custom exception -- voting eligibility

``` java
class AgeException extends Exception {
    AgeException(String message) {
        super(message);
    }
}

class Main {
    static void checkAge(int age) throws AgeException {
        if (age < 18) {
            throw new AgeException("Not eligible to vote");
        }

        System.out.println("Eligible to vote");
    }

    public static void main(String[] args) {
        try {
            checkAge(16);
        } catch (AgeException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

## 30. Demonstrate `throw` and `throws`

``` java
class Main {
    static void checkNumber(int n) throws Exception {
        if (n < 0) {
            throw new Exception("Negative number is not allowed");
        }

        System.out.println("Number: " + n);
    }

    public static void main(String[] args) {
        try {
            checkNumber(-5);
        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }
}
```

------------------------------------------------------------------------

# Part 6: Output-Based and Conceptual Questions

## 31. Output when one reference is assigned to another

``` java
class A {
    int x;
}

class Main {
    public static void main(String[] args) {
        A ob1 = new A();
        ob1.x = 100;

        A ob2 = new A();
        ob2.x = 200;

        ob2 = ob1;
        ob2.x = 500;

        System.out.println(ob1.x);
        System.out.println(ob2.x);
    }
}
```

**Output:**

``` text
500
500
```

Both references point to the same object after `ob2 = ob1`.

## 32. Constructor calling order in multilevel inheritance

``` java
class A {
    A() {
        System.out.println("A");
    }
}

class B extends A {
    B() {
        System.out.println("B");
    }
}

class C extends B {
    C() {
        System.out.println("C");
    }
}

class Main {
    public static void main(String[] args) {
        C obj = new C();
    }
}
```

**Output:**

``` text
A
B
C
```

Parent constructors execute before child constructors.

## 33. What happens when a child overrides a parent method?

``` java
class Parent {
    void show() {
        System.out.println("Parent");
    }
}

class Child extends Parent {
    @Override
    void show() {
        System.out.println("Child");
    }
}

class Main {
    public static void main(String[] args) {
        Parent obj = new Child();
        obj.show();
    }
}
```

**Output:**

``` text
Child
```

The overridden method is selected at runtime based on the actual object.

## 34. Parameterized constructor without a default constructor

``` java
class Student {
    Student(int roll) {
        System.out.println("Roll: " + roll);
    }
}

class Main {
    public static void main(String[] args) {
        Student s = new Student(10);
        // Student s2 = new Student(); // Compilation error
    }
}
```

**Output:**

``` text
Roll: 10
```

If a programmer declares any constructor, Java does not automatically
provide a default no-argument constructor. Calling `new Student()` here
causes a compilation error.

## 35. Can an abstract class have a constructor?

**Yes.** Its constructor executes when a concrete subclass object is
created.

``` java
abstract class A {
    A() {
        System.out.println("Abstract class constructor");
    }

    abstract void show();
}

class B extends A {
    B() {
        System.out.println("Child class constructor");
    }

    void show() {
        System.out.println("Show method");
    }
}

class Main {
    public static void main(String[] args) {
        B obj = new B();
        obj.show();
    }
}
```

**Output:**

``` text
Abstract class constructor
Child class constructor
Show method
```

## 36. What happens when two interfaces have the same default method?

The implementing class must override that method to resolve the
ambiguity. It can call a specific interface implementation using
`InterfaceName.super.methodName()`.

``` java
interface A {
    default void show() {
        System.out.println("A");
    }
}

interface B {
    default void show() {
        System.out.println("B");
    }
}

class C implements A, B {
    public void show() {
        A.super.show();
        B.super.show();
    }
}

class Main {
    public static void main(String[] args) {
        C obj = new C();
        obj.show();
    }
}
```

**Output:**

``` text
A
B
```

## 37. What happens when a final method is overridden?

**It causes a compilation error.** A final method cannot be overridden
in a subclass.

``` java
class A {
    final void show() {
        System.out.println("Parent");
    }
}

class B extends A {
    // void show() {
    //     System.out.println("Child");
    // }
    // Uncommenting the method above causes a compilation error.
}

class Main {
    public static void main(String[] args) {
        B obj = new B();
        obj.show();
    }
}
```

**Output:**

``` text
Parent
```

## 38. What happens when an exception occurs with multiple catch blocks?

Only the matching catch block executes. The remaining statements inside
the `try` block are skipped, and execution continues after the catch
blocks.

``` java
class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 30};

        try {
            System.out.println("Start");
            int x = 10 / 0;
            System.out.println(arr[5]);
        } catch (ArithmeticException e) {
            System.out.println("Arithmetic exception caught");
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Array exception caught");
        }

        System.out.println("End");
    }
}
```

**Output:**

``` text
Start
Arithmetic exception caught
End
```

------------------------------------------------------------------------

# Java Exception Handling – 30 Lab Programs

**Note:** Save each program in a separate `.java` file using the public class name shown in the code.

---

## A. Basic Exception Handling

### 1. Demonstrate `NullPointerException`

```java
public class NullPointerDemo {
    public static void main(String[] args) {
        String str = null;

        try {
            System.out.println(str.length());
        } catch (NullPointerException e) {
            System.out.println("NullPointerException handled");
        }
    }
}
```

### 2. Handle `NumberFormatException` using try-catch

```java
public class NumberFormatDemo {
    public static void main(String[] args) {
        String str = "abc";

        try {
            int num = Integer.parseInt(str);
            System.out.println(num);
        } catch (NumberFormatException e) {
            System.out.println("Invalid number format");
        }
    }
}
```

### 3. Handle `StringIndexOutOfBoundsException`

```java
public class StringIndexDemo {
    public static void main(String[] args) {
        String str = "Java";

        try {
            System.out.println(str.charAt(10));
        } catch (StringIndexOutOfBoundsException e) {
            System.out.println("Invalid string index");
        }
    }
}
```

### 4. Demonstrate multiple catch blocks

```java
public class MultipleCatchDemo {
    public static void main(String[] args) {
        try {
            int arr[] = {10, 20, 30};
            int a = 10 / 0;
            System.out.println(arr[5]);
        } catch (ArithmeticException e) {
            System.out.println("Division by zero");
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Invalid array index");
        } catch (Exception e) {
            System.out.println("Some other exception occurred");
        }
    }
}
```

### 5. Parent exception class handles child exception object

```java
public class ParentCatchDemo {
    public static void main(String[] args) {
        try {
            int num = 10 / 0;
        } catch (Exception e) {
            System.out.println("Parent class handled: " + e);
        }
    }
}
```

---

## B. Finally Block

### 6. Finally executes when no exception occurs

```java
public class FinallyNormalDemo {
    public static void main(String[] args) {
        try {
            System.out.println("Inside try block");
        } catch (Exception e) {
            System.out.println("Exception handled");
        } finally {
            System.out.println("Finally block executed");
        }
    }
}
```

### 7. Finally executes when an exception occurs and is handled

```java
public class FinallyExceptionDemo {
    public static void main(String[] args) {
        try {
            int num = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Exception handled");
        } finally {
            System.out.println("Finally block executed");
        }
    }
}
```

### 8. Nested try-catch blocks with separate finally blocks

```java
public class NestedFinallyDemo {
    public static void main(String[] args) {
        try {
            System.out.println("Outer try");

            try {
                System.out.println("Inner try");
                int num = 10 / 0;
            } catch (ArithmeticException e) {
                System.out.println("Inner catch");
            } finally {
                System.out.println("Inner finally");
            }

        } catch (Exception e) {
            System.out.println("Outer catch");
        } finally {
            System.out.println("Outer finally");
        }
    }
}
```

### 9. Execution order of nested try, catch and finally blocks

```java
public class NestedOrderDemo {
    public static void main(String[] args) {
        try {
            System.out.println("1. Outer try");

            try {
                System.out.println("2. Inner try");
                int num = 10 / 0;
            } catch (ArithmeticException e) {
                System.out.println("3. Inner catch");
            } finally {
                System.out.println("4. Inner finally");
            }

            System.out.println("5. After inner block");

        } catch (Exception e) {
            System.out.println("Outer catch");
        } finally {
            System.out.println("6. Outer finally");
        }
    }
}
```

### 10. Use finally to close a file

```java
import java.io.*;

public class CloseFileDemo {
    public static void main(String[] args) {
        FileReader fr = null;

        try {
            fr = new FileReader("input.txt");
            System.out.println("File opened successfully");
        } catch (FileNotFoundException e) {
            System.out.println("File not found");
        } finally {
            try {
                if (fr != null) {
                    fr.close();
                    System.out.println("File closed");
                }
            } catch (IOException e) {
                System.out.println("Error while closing file");
            }
        }
    }
}
```

---

## C. Throw and Throws

### 11. Use throw to check positive or negative number

```java
public class PositiveNegativeDemo {
    public static void main(String[] args) {
        int num = -5;

        try {
            if (num < 0) {
                throw new ArithmeticException("Number is negative");
            }
            System.out.println("Number is positive or zero");
        } catch (ArithmeticException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

### 12. Use throw to check voting eligibility

```java
public class VotingDemo {
    public static void main(String[] args) {
        int age = 16;

        try {
            if (age < 18) {
                throw new ArithmeticException("Not eligible to vote");
            }
            System.out.println("Eligible to vote");
        } catch (ArithmeticException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

### 13. Use throws to handle IOException

```java
import java.io.*;

public class ThrowsIOExceptionDemo {
    static void readFile() throws IOException {
        FileReader fr = new FileReader("input.txt");
        fr.close();
    }

    public static void main(String[] args) {
        try {
            readFile();
            System.out.println("File operation completed");
        } catch (IOException e) {
            System.out.println("IOException handled");
        }
    }
}
```

### 14. Demonstrate the difference between throw and throws

```java
public class ThrowThrowsDemo {
    static void checkAge(int age) throws Exception {
        if (age < 18) {
            throw new Exception("Not eligible");
        }
        System.out.println("Eligible");
    }

    public static void main(String[] args) {
        try {
            checkAge(16);
        } catch (Exception e) {
            System.out.println(e.getMessage());
        }
    }
}
```

### 15. One method throws an exception and another method handles it

```java
public class MethodExceptionDemo {
    static void divide() throws ArithmeticException {
        int num = 10 / 0;
        System.out.println(num);
    }

    static void handleException() {
        try {
            divide();
        } catch (ArithmeticException e) {
            System.out.println("Exception handled in another method");
        }
    }

    public static void main(String[] args) {
        handleException();
    }
}
```

---

## D. User-Defined Exceptions

### 16. Custom `LowBalanceException` for bank withdrawal

```java
class LowBalanceException extends Exception {
    LowBalanceException(String message) {
        super(message);
    }
}

public class BankWithdrawalDemo {
    static void withdraw(int balance, int amount) throws LowBalanceException {
        if (amount > balance) {
            throw new LowBalanceException("Low balance");
        }
        System.out.println("Withdrawal successful");
        System.out.println("Remaining balance: " + (balance - amount));
    }

    public static void main(String[] args) {
        try {
            withdraw(2000, 3000);
        } catch (LowBalanceException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

### 17. Custom `InvalidAgeException` for voting eligibility

```java
class InvalidAgeException extends Exception {
    InvalidAgeException(String message) {
        super(message);
    }
}

public class InvalidAgeDemo {
    static void checkAge(int age) throws InvalidAgeException {
        if (age < 18) {
            throw new InvalidAgeException("Age must be 18 or above");
        }
        System.out.println("Eligible to vote");
    }

    public static void main(String[] args) {
        try {
            checkAge(16);
        } catch (InvalidAgeException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

### 18. Custom `InvalidMarksException` for marks between 0 and 100

```java
class InvalidMarksException extends Exception {
    InvalidMarksException(String message) {
        super(message);
    }
}

public class MarksDemo {
    static void checkMarks(int marks) throws InvalidMarksException {
        if (marks < 0 || marks > 100) {
            throw new InvalidMarksException("Marks must be between 0 and 100");
        }
        System.out.println("Valid marks: " + marks);
    }

    public static void main(String[] args) {
        try {
            checkMarks(120);
        } catch (InvalidMarksException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

### 19. Custom `InsufficientBalanceException` for ATM withdrawal

```java
class InsufficientBalanceException extends Exception {
    InsufficientBalanceException(String message) {
        super(message);
    }
}

public class ATMDemo {
    static void withdraw(int balance, int amount)
            throws InsufficientBalanceException {
        if (amount > balance) {
            throw new InsufficientBalanceException("Insufficient ATM balance");
        }
        System.out.println("Please collect your cash");
        System.out.println("Remaining balance: " + (balance - amount));
    }

    public static void main(String[] args) {
        try {
            withdraw(5000, 7000);
        } catch (InsufficientBalanceException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

### 20. Custom `InvalidPasswordException` for minimum 8 characters

```java
class InvalidPasswordException extends Exception {
    InvalidPasswordException(String message) {
        super(message);
    }
}

public class PasswordDemo {
    static void validatePassword(String password)
            throws InvalidPasswordException {
        if (password.length() < 8) {
            throw new InvalidPasswordException(
                "Password must contain at least 8 characters"
            );
        }
        System.out.println("Valid password");
    }

    public static void main(String[] args) {
        try {
            validatePassword("java123");
        } catch (InvalidPasswordException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

---

## E. Exception Propagation and Nested Exception

### 21. Exception propagation through Fun1(), Fun2() and Fun3()

```java
public class PropagationDemo {
    static void Fun3() {
        int num = 10 / 0;
    }

    static void Fun2() {
        Fun3();
    }

    static void Fun1() {
        Fun2();
    }

    public static void main(String[] args) {
        try {
            Fun1();
        } catch (ArithmeticException e) {
            System.out.println("Exception handled in main");
        }
    }
}
```

### 22. Handle exception inside the method where it occurs

```java
public class HandleInsideMethodDemo {
    static void Fun3() {
        try {
            int num = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Exception handled inside Fun3");
        }
    }

    static void Fun2() {
        Fun3();
    }

    static void Fun1() {
        Fun2();
    }

    public static void main(String[] args) {
        Fun1();
        System.out.println("Main method continues");
    }
}
```

### 23. Inner catch throws a new exception and outer catch handles it

```java
public class NestedThrowDemo {
    public static void main(String[] args) {
        try {
            try {
                int num = 10 / 0;
            } catch (ArithmeticException e) {
                System.out.println("Inner catch");
                throw new RuntimeException("New exception thrown");
            } finally {
                System.out.println("Inner finally");
            }
        } catch (RuntimeException e) {
            System.out.println("Outer catch: " + e.getMessage());
        } finally {
            System.out.println("Outer finally");
        }
    }
}
```

### 24. Execution order of inner and outer finally blocks

```java
public class FinallyOrderDemo {
    public static void main(String[] args) {
        try {
            System.out.println("Outer try");

            try {
                System.out.println("Inner try");
                int num = 10 / 0;
            } finally {
                System.out.println("Inner finally");
            }

        } catch (ArithmeticException e) {
            System.out.println("Outer catch");
        } finally {
            System.out.println("Outer finally");
        }
    }
}
```

### 25. Exception propagation using ArithmeticException

```java
public class ArithmeticPropagationDemo {
    static void method1() {
        method2();
    }

    static void method2() {
        method3();
    }

    static void method3() {
        int result = 20 / 0;
    }

    public static void main(String[] args) {
        try {
            method1();
        } catch (ArithmeticException e) {
            System.out.println("ArithmeticException handled in main");
        }
    }
}
```

---

## F. Checked and Unchecked Exceptions

### 26. Demonstrate a checked exception using FileReader

```java
import java.io.*;

public class CheckedExceptionDemo {
    public static void main(String[] args) {
        try {
            FileReader fr = new FileReader("input.txt");
            System.out.println("File opened");
            fr.close();
        } catch (IOException e) {
            System.out.println("Checked exception handled");
        }
    }
}
```

### 27. Demonstrate an unchecked exception using division by zero

```java
public class UncheckedExceptionDemo {
    public static void main(String[] args) {
        try {
            int result = 10 / 0;
            System.out.println(result);
        } catch (ArithmeticException e) {
            System.out.println("Unchecked exception handled");
        }
    }
}
```

### 28. Handle FileNotFoundException

```java
import java.io.*;

public class FileNotFoundDemo {
    public static void main(String[] args) {
        try {
            FileReader fr = new FileReader("missing.txt");
            fr.close();
        } catch (FileNotFoundException e) {
            System.out.println("File does not exist");
        } catch (IOException e) {
            System.out.println("Error while closing file");
        }
    }
}
```

### 29. Demonstrate InterruptedException using Thread.sleep()

```java
public class InterruptedDemo {
    public static void main(String[] args) {
        try {
            System.out.println("Thread is sleeping");
            Thread.sleep(2000);
            System.out.println("Thread woke up");
        } catch (InterruptedException e) {
            System.out.println("Thread was interrupted");
        }
    }
}
```

### 30. Difference between checked and unchecked exceptions

```java
import java.io.*;

public class CheckedUncheckedDemo {
    public static void main(String[] args) {
        // Checked exception: must be caught or declared
        try {
            FileReader fr = new FileReader("input.txt");
            fr.close();
        } catch (IOException e) {
            System.out.println("Checked exception handled");
        }

        // Unchecked exception: does not need to be caught or declared
        try {
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Unchecked exception handled");
        }
    }
}
```

---

## Quick Revision

- **try:** Contains code that may cause an exception.
- **catch:** Handles an exception.
- **finally:** Runs after try/catch in normal completion, including when an exception is handled.
- **throw:** Explicitly throws an exception object.
- **throws:** Declares exceptions that a method may pass to its caller.
- **Checked exception:** Must be caught or declared, e.g. `IOException`.
- **Unchecked exception:** A `RuntimeException` or its subclass, e.g. `ArithmeticException`.
- **Exception propagation:** An exception moves up the call stack until a matching catch block handles it.
- **Custom exception:** Create a class extending `Exception` for a checked custom exception.
- **Catch order:** Write child/specific exception catches before parent/general exception catches.
