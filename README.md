# Object Oriented Programming (OOP) in Java --- Clean Notes

## What is OOP?

Object Oriented Programming (OOP) is a programming paradigm used to
design software using **objects and classes**.

------------------------------------------------------------------------

## Class

A **class** is a blueprint or template used to create objects.\
It represents data and behaviour together.

-   It is a **user‑defined data type**
-   A class itself does **not occupy memory** until objects are created.

### Example 1

``` java
class Student {
    int id;
    String name;
}
```

### Example 2

``` java
class Car {
    String model;
    int speed;
}
```

------------------------------------------------------------------------

## Object

An **object** is a real‑world entity or instance of a class.

-   Memory is allocated when an object is created.
-   Object contains data members and member functions.

### Example 1

``` java
Student s1 = new Student();
```

### Example 2

``` java
Car c1 = new Car();
```

------------------------------------------------------------------------

## Memory Concept

When an object is created: - The object is stored in **heap memory** -
The reference variable is stored in **stack memory**

------------------------------------------------------------------------

## this Keyword

`this` refers to the **current instance** of the class.

### Uses

1.  Refer to current class variables
2.  Pass current object to another method

### Example 1

``` java
class Demo {
    int x;
    Demo(int x) {
        this.x = x;
    }
}
```

### Example 2

``` java
void display(Demo obj) { }
display(this);
```

------------------------------------------------------------------------

## Constructors

Constructors are special methods executed during object creation.

### Rules

-   Same name as class
-   No return type
-   Called automatically

### Types of Constructors

### 1. Non‑Parameterized Constructor

``` java
class A {
    A() {
        System.out.println("Default Constructor");
    }
}
```

``` java
class Person {
    Person() {
        System.out.println("Hello");
    }
}
```

### 2. Parameterized Constructor

``` java
class Student {
    int id;
    Student(int id) {
        this.id = id;
    }
}
```

``` java
class Box {
    int length;
    Box(int l) {
        length = l;
    }
}
```

### 3. Copy Constructor (User Defined in Java)

``` java
class Test {
    int x;
    Test(int x) {
        this.x = x;
    }
    Test(Test t) {
        this.x = t.x;
    }
}
```

``` java
class Data {
    int value;
    Data(Data d) {
        value = d.value;
    }
}
```

------------------------------------------------------------------------

## Garbage Collection

-   Java uses **Garbage Collector** to remove unused objects
    automatically.
-   C++ uses **destructors** (Java does not have destructors).

------------------------------------------------------------------------

# Four Pillars of OOP

## 1. Polymorphism

Ability of a method to take multiple forms.

### Compile Time Polymorphism (Method Overloading)

Same method name with different parameters.

Example 1:

``` java
int add(int a,int b) { return a+b; }
double add(double a,double b) { return a+b; }
```

Example 2:

``` java
void print(int a) { }
void print(String s) { }
```

### Run Time Polymorphism (Method Overriding)

Same method signature but different implementation in child class.

Example 1:

``` java
class Parent {
    void show() { }
}
class Child extends Parent {
    void show() { }
}
```

Example 2:

``` java
class Animal { void sound(){} }
class Dog extends Animal { void sound(){} }
```

------------------------------------------------------------------------

## 2. Inheritance

Child class acquires properties of parent class using `extends`.

### Types of Inheritance

### Single Inheritance

``` java
class A { }
class B extends A { }
```

``` java
class Animal { }
class Dog extends Animal { }
```

### Hierarchical Inheritance

``` java
class A { }
class B extends A { }
class C extends A { }
```

``` java
class Shape { }
class Circle extends Shape { }
class Square extends Shape { }
```

### Multilevel Inheritance

``` java
class A { }
class B extends A { }
class C extends B { }
```

``` java
class Animal { }
class Mammal extends Animal { }
class Dog extends Mammal { }
```

### Hybrid Inheritance

Hybrid inheritance is achieved in Java using **interfaces**.

``` java
interface A { }
class B { }
class C extends B implements A { }
```

``` java
interface Printable { }
interface Showable { }
class Demo implements Printable,Showable { }
```

------------------------------------------------------------------------

## Packages in Java

Packages are collections of related classes and interfaces.

Examples: - java.util - java.lang

------------------------------------------------------------------------

## Access Modifiers

### public

Accessible everywhere.

### private

Accessible only within the same class.

### protected

Accessible within package and outside via inheritance.

### default

Accessible only within package.

Example 1:

``` java
public class Test { }
```

Example 2:

``` java
class Demo { }
```

------------------------------------------------------------------------

## 3. Encapsulation

Binding data and methods into a single unit.

-   Achieved using private variables and public getters/setters.

Example 1:

``` java
class Student {
    private int id;
    public void setId(int id) { this.id=id; }
    public int getId() { return id; }
}
```

Example 2:

``` java
class Bank {
    private double balance;
    public void deposit(double amt){ balance+=amt; }
}
```

------------------------------------------------------------------------

## 4. Abstraction

Hiding implementation details and showing only functionality.

### Abstract Class

-   Can have abstract & non‑abstract methods
-   Cannot be instantiated

Example 1:

``` java
abstract class Shape {
    abstract void draw();
}
```

Example 2:

``` java
abstract class Vehicle {
    abstract void start();
}
```

### Interface (Pure Abstraction)

-   All fields are public static final
-   All methods are public abstract

Example 1:

``` java
interface A {
    void show();
}
```

Example 2:

``` java
interface Printable {
    void print();
}
```

------------------------------------------------------------------------

# Author

Prepared on: 2026-02-17
