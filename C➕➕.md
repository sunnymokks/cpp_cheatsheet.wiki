
***

# Ctor & Dtor
`ClassName (const ClassName &old_obj); `
1. Compiler will help to generate copy ctor. It does member wise copy between objects.
2. User defined copy constructor is needed for deep copy - to allocate separated resource.

**Why argument to a copy constructor must be passed as a reference?**

A copy constructor is called when an object is passed by value. Copy constructor itself is a function. So if we pass argument by value in a copy constructor, a call to copy constructor would be made to call copy constructor which becomes a non-terminating chain of calls. Therefore compiler doesn’t allow parameters to be pass by value.

**Why copy constructor argument should be const in C++?**

https://www.geeksforgeeks.org/copy-constructor-argument-const/

***

# Inheritance
Object Slicing - when a derived class object is assigned to a base class object

***

# Casting
### dynamic_cast
* converting from pointer-to-derived to pointer-to-base, with type-safety check
* convert from pointer-to-base to pointer-to-derived, with type-safety check

### static_cast
* general purpose casting, without type-safety check
* NOT: struct -> int
* NOT: double -> pointer
* NOT: remove constness

### const_cast
* remove constness
* remove volitileness

### reinterpret_cast
* implementation-defined type convention.
