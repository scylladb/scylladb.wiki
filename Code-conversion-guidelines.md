# General

 * Copy code comments where they make sense
 * Keep unconverted Java code in `#if 0` blocks

# Lexical

 * Filenames: `SomeFile.java` -> `some_file.hh`, possibly `some_file.cc`
 * Packages/namespaces: strip `org.apache.cassandra`, rest of package name becomes the namespace.
 * Keep the directory structure (but strip org/apache/cassandra/).
 * Class and method names: `SomeClass` -> `some_class`, `someMethod()` -> `some_method()`.

# Semantics

## References

Every Java object reference is a pointer. The object can be shared among multiple references, and is garbage collected when no references exist.  The closest parallel in C++ is shared_ptr<>, but we don't want the code to be littered with them.

 * When possible, use values instead of references: `List<Foo>` -> `std::vector<foo>`, not `std::vector<shared_ptr<foo>`.
 * If a method only looks at an argument, the signature should specify a `const` reference.
 * If a method takes ownership of an argument, pass it by value (and the caller can use `std::move()`).
 * If both caller and callee continue using the object, use a `shared_ptr<>` (or a raw pointer if the lifetime is otherwise taken care of).

## Containers

Java uses an interface/implementation pair (`List` and `ArrayList`).  C++ uses an implementation class (`std::vector<>`) and iterator interfaces.  So both `List` and `ArrayList` should be converted to the implementation class.

Which implementation class is used depends on the usage.  For lists, prefer `vector<>`, only using `list<>` if front or middle insertion is needed.  For sets and maps, prefer the unordered variants unless sorting is needed.

## `Object` methods

Java code depends on `Object` base methods such as `equals()` or `hashCode()`.  For simple (non-polymorphic) types we can simply implement `operator==()` and `std::hash<>`.  For type hierarchies these might need to delegate to a virtual method inside the base class.