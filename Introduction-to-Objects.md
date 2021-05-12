## Three explicit keywords
_Java uses three explicit keywords to set the boundaries in a class_: **public**, **private** and **protected**.
1. **public** means the following element is available to everyone.
2. The **private** keyword, on the other hand, means that no one can access the element except you, the creator of the type, inside methods of that type. _Someone who tries to access a **private** member will get a compile-time error._
3. The **protected** keyword acts like **private**, with the exception that an inheriting class has access to **protected** members, but no **private** members.

Java also has a "default" access, called _package access_. Classes can access the members of other classes in the same _package_ (library component), but outside of the package those same members appear to be **private**.

## Concurrent programming
There's a large class of problems in which you're simply trying to partition the problem into separately running pieces (tasks) so that the whole program can be more responsive. Within a program, these separately running pieces are called _threads_, and the general concept is called _concurrency_.