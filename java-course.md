# Complete Java Programming Course

A full Java course from basics to advanced — variables, control flow, OOP, collections, generics, file I/O, multithreading, and streams. Each chapter includes explanations and runnable code examples.

## Table of Contents

1. [Variables, Data Types & Operators](#chapter-1--variables-data-types--operators)
2. [Control Flow](#chapter-2--control-flow)
3. [Arrays & Strings](#chapter-3--arrays--strings)
4. [OOP Basics — Classes & Objects](#chapter-4--oop-basics--classes--objects)
5. [Inheritance, Polymorphism & Abstraction](#chapter-5--inheritance-polymorphism--abstraction)
6. [Interfaces](#chapter-6--interfaces)
7. [Exception Handling](#chapter-7--exception-handling)
8. [Collections Framework](#chapter-8--collections-framework)
9. [Generics](#chapter-9--generics)
10. [File I/O](#chapter-10--file-io)
11. [Multithreading Basics](#chapter-11--multithreading-basics)
12. [Lambda Expressions & Streams](#chapter-12--lambda-expressions--streams)

---

## Chapter 1 — Variables, Data Types & Operators

Java is "statically typed" — every variable must declare its type.

```java
int age = 25;                  // whole numbers
double price = 19.99;          // decimals
char grade = 'A';              // single character
boolean isFun = true;          // true/false only
String name = "Jemin";         // text (technically an object, not primitive)
```

### Constants
```java
final double PI = 3.14159;     // 'final' = value can never change
```

### Operators
```
Arithmetic: +  -  *  /  %  (modulus = remainder)
```
Note: `int / int = int` (drops decimals!) — cast to double to fix: `(double) a / b`

```
Comparison: >  <  ==  !=  (returns true/false)
Logical: && (AND - both true)  ||  (OR - at least one true)  ! (NOT - flips it)
```

### Type Casting
```java
int myInt = (int) 9.78;     // "narrowing" — needs explicit cast, loses decimals
double d = 100;             // "widening" — happens automatically
```

### Strings
```java
String combined = "Java" + " " + "Programming";
combined.length();
combined.toUpperCase();
combined.toLowerCase();
combined.contains("Prog");
combined.replace("Java", "Kotlin");
combined.substring(0, 4);
```

### Reading User Input
```java
Scanner scanner = new Scanner(System.in);
String name = scanner.nextLine();   // reads a line of text
int age = scanner.nextInt();        // reads a number
scanner.close();                    // always close when done
```

> **Key takeaway:** Java forces you to be explicit about types. This prevents many bugs other languages allow silently.

---

## Chapter 2 — Control Flow

### If / Else If / Else
```java
if (score >= 90) {
    grade = "A";
} else if (score >= 80) {
    grade = "B";
} else {
    grade = "F";
}
```

### Ternary Operator
```java
String result = (number % 2 == 0) ? "Even" : "Odd";
```

### Switch Statement
```java
switch (day) {
    case 1: dayName = "Monday"; break;
    case 2: dayName = "Tuesday"; break;
    default: dayName = "Weekend";
}
```

Modern switch (Java 14+):
```java
String dayName = switch (day) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    default -> "Weekend";
};
```

### For Loop — use when you know exactly how many times to repeat
```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

### While Loop — use when you don't know how many times in advance
```java
while (countdown > 0) {
    System.out.println(countdown);
    countdown--;
}
```

### Do-While Loop — always runs at least once
```java
do {
    System.out.println(x);
    x++;
} while (x < 10);
```

### Break vs Continue
```java
break;     // exits the loop completely
continue;  // skips just this iteration, moves to next
```

> **Key takeaway:** `for` = known repeat count, `while` = unknown repeat count, `do-while` = must run at least once.

---

## Chapter 3 — Arrays & Strings

### Creating Arrays (fixed size, same type)
```java
int[] numbers = {10, 20, 30, 40, 50};
String[] fruits = new String[3];
fruits[0] = "Apple";

numbers[0];          // first element (zero-indexed!)
numbers.length;      // size of array (property, not method)
```

### Looping Through Arrays
```java
for (int i = 0; i < numbers.length; i++) { ... }      // standard
for (String fruit : fruits) { ... }                    // for-each (cleaner)
```

### Arrays Utility Methods (`java.util.Arrays`)
```java
Arrays.toString(numbers);     // prints array nicely
Arrays.sort(numbers);         // sorts ascending, in-place
Arrays.copyOf(numbers, 3);    // copies first 3 elements
```

### 2D Arrays (grids/matrices)
```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6}
};
matrix[1][2];   // row 1, column 2
```

### String Methods
```java
sentence.trim();              // removes leading/trailing spaces
sentence.split(" ");          // splits into array by space
sentence.charAt(0);           // gets character at index
sentence.indexOf("word");     // finds position of substring
sentence.startsWith("Java");  // true/false
```

### String Immutability
Strings never change once created. Every "modification" creates a **new** string:
```java
String modified = original.concat(" World"); // original is unchanged!
```

### StringBuilder — for many changes, much more efficient than String
```java
StringBuilder sb = new StringBuilder();
sb.append("Java").append(" is").append(" awesome!");
sb.reverse();
sb.toString();
```

> **Key takeaway:** Arrays = fixed size, same type. Strings are immutable — use StringBuilder when doing lots of text modifications.

---

## Chapter 4 — OOP Basics — Classes & Objects

A **class** is a blueprint. An **object** is an actual instance built from that blueprint. Example: "Car" is the class. Your red Toyota is an object of that class.

### Defining a Class
```java
public class Car {
    String brand;
    String color;
    private int speed;     // 'private' = encapsulated, hidden from outside

    // Constructor — runs automatically when you create the object
    public Car(String brand, String color) {
        this.brand = brand;     // 'this' = the current object being built
        this.color = color;
        this.speed = 0;
    }

    public void accelerate(int amount) {
        speed += amount;
    }

    // Getter/Setter — safe way to access a private field
    public int getSpeed() { return speed; }
    public void setSpeed(int speed) {
        if (speed >= 0) this.speed = speed;   // validation protects data
    }
}
```

### Creating Objects
```java
Car car1 = new Car("Tesla", "Red");
car1.accelerate(50);
System.out.println(car1.getSpeed());
```

### Constructor Overloading
You can have multiple constructors with different parameters in the same class:
```java
public Car(String brand) { ... }   // a simpler version
```

### Each Object Is Independent
```java
Car car2 = new Car("Toyota", "Blue");
```
`car1` and `car2` have their own separate data — changing one never affects the other.

### Arrays of Objects
```java
Car[] garage = new Car[3];
garage[0] = new Car("BMW", "Black");
```

> **Key takeaway:** Encapsulation (private fields + public getters/setters) protects your data from being changed incorrectly from outside the class.

---

## Chapter 5 — Inheritance, Polymorphism & Abstraction

### Inheritance — a class can inherit fields/methods from a parent class
```java
public class Animal {
    String name;
    public void eat() { System.out.println(name + " is eating"); }
    public void makeSound() { System.out.println("generic sound"); }
}

public class Dog extends Animal {   // 'extends' = inherits everything from Animal
    public Dog(String name) {
        super(name);    // calls the parent's constructor
    }

    @Override                        // this overrides the parent's version
    public void makeSound() {
        System.out.println(name + " barks: Woof!");
    }

    public void fetch() {            // Dog-only method, not in Animal
        System.out.println(name + " fetches the ball");
    }
}
```

### Polymorphism — one parent type, many different behaviors
```java
Animal[] animals = { new Dog("Rex"), new Cat("Whiskers") };
for (Animal a : animals) {
    a.makeSound();   // Java automatically calls the right version for each object!
}
```

### Abstraction — abstract classes force structure but let subclasses decide HOW
```java
public abstract class Shape {
    public abstract double calculateArea();   // no body — subclasses must implement
    public void displayInfo() {                // normal method, shared by all subclasses
        System.out.println("Area: " + calculateArea());
    }
}

public class Circle extends Shape {
    double radius;
    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}

// Shape s = new Shape();  ❌ NOT allowed — can't instantiate an abstract class directly!
Shape c = new Circle();    // ✅ but CAN reference it through a subclass
```

> **Key takeaway:** Inheritance = reuse code. Polymorphism = same call, different behavior depending on actual object. Abstraction = force a contract, let subclasses fill in the details.

---

## Chapter 6 — Interfaces

An interface declares **what** methods a class must have — never **how**. Unlike abstract classes, a class can implement **multiple** interfaces.

### Defining an Interface
```java
public interface Payable {
    double calculatePayment();      // no body — implementing classes MUST provide one

    default void printSlip() {       // 'default' = has a body, optional to override (Java 8+)
        System.out.println("Due: $" + calculatePayment());
    }

    static String currency() {       // static method, called directly on interface name
        return "USD";
    }
}
```

### Implementing an Interface
```java
public class Employee implements Payable {
    double rate; int hours;

    @Override
    public double calculatePayment() {
        return rate * hours;
    }
}
```

### Implementing Multiple Interfaces
```java
public class Employee implements Payable, Workable {
    // must implement methods from BOTH interfaces
}
```

### Polymorphism via Interfaces
Two totally unrelated classes (no shared parent) can both be treated the same way, as long as they implement the same interface:

```java
Payable[] payables = { new Employee(...), new Freelancer(...) };
for (Payable p : payables) {
    p.printSlip();   // works for BOTH, even though they calculate payment differently!
}
```

> **Key takeaway:** Interfaces let unrelated classes share a common contract. Use interfaces when classes don't share a natural "is-a" parent relationship, but still need to guarantee the same behavior/methods.

---

## Chapter 7 — Exception Handling

### Basic Try/Catch
```java
try {
    int[] numbers = {1, 2, 3};
    System.out.println(numbers[5]);    // throws an exception — index doesn't exist!
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Error: " + e.getMessage());
}
// Program keeps running after this — it doesn't crash!
```

### Multiple Catch Blocks
```java
try {
    System.out.println(10 / 0);
} catch (ArithmeticException e) {
    System.out.println("Math error");
} catch (Exception e) {              // generic fallback — always put this LAST
    System.out.println("Other error");
}
```

### Finally Block — always runs, no matter what happens
```java
try {
    riskyOperation();
} catch (Exception e) {
    handleError();
} finally {
    System.out.println("This always runs - good for closing files/connections");
}
```

### Custom Exceptions — create your own error types
```java
public class InsufficientFundsException extends Exception {
    public InsufficientFundsException(String message) {
        super(message);
    }
}

public void withdraw(double amount) throws InsufficientFundsException {
    if (amount > balance) {
        throw new InsufficientFundsException("Not enough funds!");
    }
}
```

### Checked vs Unchecked Exceptions
- **Checked** (extends `Exception`) — compiler forces you to handle it (try/catch or throws)
- **Unchecked** (extends `RuntimeException`) — usually bugs, compiler does NOT force handling
  - Examples: `ArithmeticException`, `NullPointerException`, `ArrayIndexOutOfBoundsException`

### Try-With-Resources — auto-closes resources
```java
try (Scanner sc = new Scanner(input)) {
    // use sc here
}  // automatically closed here, even if an exception happens!
```

> **Key takeaway:** Always handle exceptions instead of letting your program crash. Use custom exceptions for domain-specific errors that are clearer than generic ones.

---

## Chapter 8 — Collections Framework

### ArrayList — resizable array, ordered, allows duplicates
```java
ArrayList<String> fruits = new ArrayList<>();
fruits.add("Apple");
fruits.get(0);
fruits.remove("Apple");
fruits.set(0, "Mango");        // replace at index
fruits.contains("Banana");
```

### LinkedList — optimized for adding/removing at the ends
```java
LinkedList<Integer> list = new LinkedList<>();
list.addFirst(5);
list.addLast(30);
```

### HashMap — key-value pairs, fast lookup, no guaranteed order
```java
HashMap<String, Integer> ages = new HashMap<>();
ages.put("Jemin", 25);
ages.get("Jemin");
ages.containsKey("Jemin");
for (Map.Entry<String, Integer> entry : ages.entrySet()) {
    System.out.println(entry.getKey() + " -> " + entry.getValue());
}
```

### HashSet — stores unique values only, duplicates auto-removed
```java
HashSet<String> uniqueNames = new HashSet<>();
uniqueNames.add("Java");
uniqueNames.add("Java");    // ignored, already exists
```

### TreeMap / TreeSet — automatically sorted versions of HashMap/HashSet

### Queue — FIFO (First In First Out)
```java
Queue<String> q = new LinkedList<>();
q.offer("A");          // add to back
q.poll();               // remove from front
```

### Stack — LIFO (Last In First Out)
```java
Stack<String> stack = new Stack<>();
stack.push("page1");
stack.pop();            // removes the TOP (most recently added)
```

### Iterator — safely remove items while looping (a for-each loop would crash here!)
```java
Iterator<Integer> it = list.iterator();
while (it.hasNext()) {
    int val = it.next();
    if (val % 2 == 0) it.remove();
}
```

### Collections Utility Methods
```java
Collections.sort(list);
Collections.reverse(list);
Collections.max(list);
Collections.min(list);
```

> **Key takeaway:** ArrayList = general purpose list. HashMap = key-value lookups. HashSet = unique values. Queue/Stack = specific ordering rules (FIFO/LIFO).

---

## Chapter 9 — Generics

### Generic Class
```java
public class Box<T> {                 // T = placeholder type, decided when used
    private T content;
    public void set(T content) { this.content = content; }
    public T get() { return content; }
}

Box<String> stringBox = new Box<>();
stringBox.set("Hello");

Box<Integer> intBox = new Box<>();
intBox.set(42);
```

### Generic Method
```java
static <T> void printArray(T[] array) {
    for (T item : array) System.out.println(item);
}
// works with ANY array type — Integer[], String[], etc.
```

### Bounded Type Parameters — restrict T to certain types only
```java
static <T extends Number> double sumAll(ArrayList<T> list) {
    double total = 0;
    for (T item : list) total += item.doubleValue();  // safe because T is guaranteed a Number
    return total;
}
```

### Why Generics Matter — compile-time type safety
```java
ArrayList<String> names = new ArrayList<>();
names.add("Jemin");
// names.add(123);  ❌ Compile error! Can't mix types — caught BEFORE running,
//                      not as a surprise crash later.
```

> **Key takeaway:** Generics let one class/method safely work with many different types, while still catching type mistakes at compile time instead of at runtime.

---

## Chapter 10 — File I/O

### Writing to a File
```java
try (FileWriter writer = new FileWriter("output.txt")) {
    writer.write("Hello, line 1\n");
    writer.write("Line 2\n");
}    // file automatically closed here
```

### Reading a File Line by Line
```java
try (BufferedReader reader = new BufferedReader(new FileReader("output.txt"))) {
    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
}
```

### Appending to an Existing File
```java
new FileWriter("output.txt", true);   // 'true' = append mode, doesn't overwrite
```

### Modern File API (`java.nio.file`) — simpler, since Java 7+
```java
Path path = Paths.get("output.txt");
List<String> allLines = Files.readAllLines(path);   // reads everything at once
Files.exists(path);                                   // check if file exists
Files.size(path);                                     // file size in bytes
```

### Deleting a File
```java
File file = new File("output.txt");
file.delete();
```

> **Key takeaway:** Always use try-with-resources for file operations so files close automatically, even if something goes wrong mid-way.

---

## Chapter 11 — Multithreading Basics

### Creating a Thread — Method 1: extend Thread
```java
class CounterThread extends Thread {
    public void run() {           // code that runs on its OWN thread
        for (int i = 1; i <= 3; i++) {
            System.out.println(i);
            Thread.sleep(200);     // pause this thread for 200ms
        }
    }
}
CounterThread t1 = new CounterThread();
t1.start();    // starts on a NEW thread — never call run() directly!
t1.join();     // main thread WAITS here until t1 finishes
```

### Creating a Thread — Method 2: implement Runnable (preferred, more flexible)
```java
class PrinterTask implements Runnable {
    public void run() { ... }
}
Thread t = new Thread(new PrinterTask());
t.start();
```

### Lambda Syntax for Threads (modern, compact)
```java
Thread t = new Thread(() -> {
    System.out.println("Running in a thread");
});
t.start();
```

### Thread Safety — `synchronized` prevents race conditions
Without synchronization, two threads modifying the SAME variable simultaneously can corrupt data (a "race condition").

```java
static synchronized void incrementCounter() {
    sharedCounter++;     // only ONE thread can run this method at a time
}
```

> **Key takeaway:** Threads let your program do multiple things "simultaneously." Always use `synchronized` (or other thread-safety tools) when multiple threads touch the SAME shared data, or you risk corrupted/incorrect results.

---

## Chapter 12 — Lambda Expressions & Streams

### Lambda Expressions — compact inline functions
```java
// Old way:
Runnable old = new Runnable() {
    public void run() { System.out.println("old way"); }
};
// New way (lambda):
Runnable modern = () -> System.out.println("new way");
```

### Functional Interfaces — common built-in ones
```java
Function<Integer, Integer> square = x -> x * x;          // 1 input, 1 output
Predicate<Integer> isEven = x -> x % 2 == 0;              // 1 input, returns true/false
Consumer<String> printer = msg -> System.out.println(msg); // 1 input, no output
Supplier<String> greeting = () -> "Hello!";                // no input, 1 output
BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b; // 2 inputs, 1 output
```

### Stream API — a pipeline for processing lists of data
```java
List<Integer> numbers = Arrays.asList(1,2,3,4,5,6,7,8,9,10);

// FILTER — keep only matching items
numbers.stream().filter(n -> n % 2 == 0).collect(Collectors.toList());

// MAP — transform each item
numbers.stream().map(n -> n * n).collect(Collectors.toList());

// CHAINING filter + map together (the real power!)
numbers.stream()
    .filter(n -> n % 2 == 0)
    .map(n -> n * n)
    .collect(Collectors.toList());

// REDUCE — combine everything into ONE result
int sum = numbers.stream().reduce(0, (a,b) -> a+b);

// SORTED, COUNT, ANYMATCH, ALLMATCH
numbers.stream().sorted().collect(Collectors.toList());
numbers.stream().filter(n -> n > 5).count();
numbers.stream().anyMatch(n -> n < 0);
numbers.stream().allMatch(n -> n > 0);
```

### Method References — shorthand for lambdas calling an existing method
```java
words.forEach(System.out::println);          // instead of: w -> System.out.println(w)
list.sorted(String::compareTo);                // instead of: (a,b) -> a.compareTo(b)
```

> **Key takeaway:** Lambdas + Streams let you write data processing in a clean, readable, functional style instead of manual loops. This is how modern, professional Java code is typically written today.

---

🎉 **Congratulations** — covering all of these chapters means you've worked through the full core Java curriculum: basics → control flow → arrays/strings → OOP → inheritance/polymorphism/abstraction → interfaces → exceptions → collections → generics → file I/O → multithreading → lambdas/streams.
