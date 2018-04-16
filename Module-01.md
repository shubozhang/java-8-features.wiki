#### 1.1 What is a Lambda expression for:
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

#### 1.2. Functional interfaces toolbox
```
new package: java.util.function // with a rich set of functional interfaces
```

* 4 categories:

// 1) Supplier: NO input argument but returns a result.  
// NOTE: This may return different values when it is being called more than once.
```
public interface Supplier<T>{ T get(); };
```

// 2) Consumer / BiConsumer: an operation that accepts one or two input arguments and returns no result
```
public interface Consumer<T> { void accept(T t); };
public interface BiConsumer<T, U>{ void accept(T t, U u); };
```

// 3) Predicate / BiPredicate: Represents a predicate (boolean-valued function) of one argument.
```
public interface Predicate<T> { boolean test(T t);};
public interface BiPredicate<T, U> { boolean test(T t, U u);};
```

// 4) Function / BiFunction : Represents a function that accepts one argument and produces a result.
```
public interface Function<T,R>{ R apply(T t);};
public interface BiFunction<T,U,R> { R apply(T t, U u); }
```

// BinaryOperator / UnaryOperatorRepresents an operation on a single operand that produces a result of the same type as its operand. 
// This is a specialization of Function for the case where the operand and result are of the same type.
```
public interface UnaryOperator<T> extends Function<T,R>{}
public interface BinaryOperator<T> extends BiFunction<T,U,R>{}
```

#### 1.3 Method references
   * ``"::"`` can be used to refer both **non-static and static** methods
```
Consumer<String> c = s -> System.out.println(s);
Consumer<String> c = System.out::println;

Comparator<Integer> c = (i1, i2) -> Integer.compare(i1,i2);
Comparator<Integer> c = Integer::compare;
```

#### 1.4 Process data in Java
* Where are out objects? Most of the time in a Collection(or maybe a List, a Set or a Map)

* Process data with lambdas
```
List<Customer> list
list.forEach(customer -> System.out.println(customer));
```
or 
```
list.forEach(System.out::println);
```

```
// default key word is a new concept in java 8. 
// It allows to change the old interfaces without breaking the existing implementations.
// It also allows new patterns.
// Static methods are also allowed in java 8 interfaces.
public interface Iterable<E> {
    default void forEach(Consumer<E> consumer) {
        for (E e : this) {
            consumer.accept(e);
        }
    }
}
```

* Examples of new patterns
```
Predicate<String> p1 = s -> s.length() < 20;
Predicate<String> p2 = s -> s.length() > 10;

Predicate<String> id = Predicate.isEqual(target);
```