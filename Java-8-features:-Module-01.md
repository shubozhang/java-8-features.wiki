1.1 What is a Lambda expression for:
* To make instances of anonymous classes easier to write and read.
* Another way to write anonymous classes
* What is the type of a lambda expression? It is a functional interface which has only one abstract method.

Functional interface examples:
```
public interface Runnable{ run(); }
```
```
public interface Comparator<T>{ int compare(T t1, T, t2); };
```

```
public interface FileFilter{ boolean accept(File pathname); };
```
Note: methods from Object class don't count.

   * What is the type of a lambda expression?
    A functional interface which is an interface with only one abstract method. @Functional Interface annotation is optional. 
    Compiler can tell that whether the interface is functional or not.
    
   * Can a lambda be put in a variable? 
    Yes. The consequences are a lambda can be taken as a method parameter, and can be returned by a method.
    
   * Is a lambda expression an object? 
    No. A lambda expression is created without using new key word. Exact answer: a lambda is an object without an identity. 
    A lambda expression should not be used as a regular object.