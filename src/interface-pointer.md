# Pointers to Interfaces

Pass interfaces by value; pointers to interfaces are almost never needed.
An interface holds a pointer to type information and a data pointer: pointer values
are stored directly; other values are referenced through a pointer to their data.

To mutate the underlying value through interface methods, use a concrete pointer
with pointer-receiver methods, not a pointer to the interface.
