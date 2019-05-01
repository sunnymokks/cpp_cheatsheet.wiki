~~~
class String
{
    public:
        // (1) default ctor 
        //    - auto-gen by compiler only if NO other user-defined ctor
        //    - compiler-generated ctor does not initialize class member
        String();

        // (2) parameterized ctor 
        //    - single parameter, also act as conversion ctor
        String(char c);            // String s = char{'d'}; [OK]
        explicit String(int i);    // String s = int{2}; [ERROR]
        String(const char* data);

        // (3) copy ctor
        //   - auto-gen by compiler if no user-defined copy ctor
        //   - auto-gen copy ctor does shadow copy only      
        // const -> data may be a temp object that must be const
        // by-ref -> if by-value, copy ctor are called infinitely.
        String(const String& data);   
                                      
        // (4) move ctor
        String(String&& data);

        // (5) dtor
        //   - auto-gen by compiler if no user-defined dtor
        //   - virtual to avoid wrong deallocation when delete derived class from base class pointer
        virtual ~String();    
        
        // (6) assignment 
        String& operator= (const String& data);

        // (7) move assignment operator
        String& operator= (String&& data);

        size_t size() const;
        const char* c_str() const;
    public:
        static int iCount;   // (8) declearation only
}

int String::iCount = 0;   // (8) definition; without this will get compilation error
~~~ 
***

# Ctor & Dtor
`ClassName (const ClassName &old_obj); `
1. Compiler will help to generate copy ctor. It does member wise copy between objects.
2. User defined copy constructor is needed for deep copy - to allocate separated resource.

Ctor cannot be virtual.

Any constructor -> No default ctor. Generate copy ctor.

**Why argument to a copy constructor must be passed as a reference?**

A copy constructor is called when an object is passed by value. Copy constructor itself is a function. So if we pass argument by value in a copy constructor, a call to copy constructor would be made to call copy constructor which becomes a non-terminating chain of calls. Therefore compiler doesn’t allow parameters to be pass by value.

**Why copy constructor argument should be const in C++?**

https://www.geeksforgeeks.org/copy-constructor-argument-const/

***

# Inheritance
friendship is not inherited.
Dtor shall be virtual in order to delete the correct object.
static class function cannot be virtual

### Object Slicing

when a derived class object is assigned to a base class object.

### Function overloading in Derived class
if a derived class redefines base class member method then all the base class methods with same name become hidden in derived class(https://www.geeksforgeeks.org/g-fact-89/)

### Runtime Polymorphism (https://www.geeksforgeeks.org/virtual-functions-and-runtime-polymorphism-in-c-set-1-introduction/)

Virtual functions allow us to create a list of base class pointers and call methods of any of the derived classes without even knowing kind of derived class object.

vtable - A table of function pointers. It is maintained per class. Available for class having virtual function. Only virtual functions go into the virtual table.

vptr - A pointer to vtable. It is maintained per object.

Compiler adds additional code at two places to maintain and use vptr.
1. Code in every constructor. This code sets vptr of the object being created. This code sets vptr to point to vtable of the class.
2. Code with polymorphic function call (e.g. bp->show() in above code). Wherever a polymorphic call is made, compiler inserts code to first look for vptr using base class pointer or reference (In the above example, since pointed or referred object is of derived type, vptr of derived class is accessed). Once vptr is fetched, vtable of derived class can be accessed. Using vtable, address of derived derived class function show() is accessed and called.

***

# inline
* It’s just a suggestion not compulsion. Compiler may or may not inline the functions you marked as inline.
* All the member function declared and defined within class are Inline by default. So no need to define explicitly.
* Virtual methods are not supposed to be inlinable.
* Template methods/functions is inlined.
* It increases locality of reference by utilizing instruction cache.
* As mentioned above it increases the executable size, which may cause thrashing in memory. More number of page fault bringing down your program performance.

(http://www.cplusplus.com/articles/2LywvCM9/)

***

# template

### generic template
template <class myType1, class myType2, class myType3> myType3 GetMax (myType1 a, myType2 b) { /* something */ };

### full template specialization
template <> double GetMax<int, float, double> (int a, float b) { /* something */ };

### partial template specialization(For class templates only)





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
* int <--> pointer
