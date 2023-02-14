## What are smart pointers?

Smart pointers are a wrap around regular raw pointers that automatically free the memory when it's no longer used, similar to other language's [Garbage collectors](https://en.wikipedia.org/wiki/Garbage_collection_(computer_science)).

## How do they work?

Simply put, when the memory becomes unused (garbage), the pointer calls `delete` on the raw pointer inside of it.

This means that a code flow that looked similar to
`````
void foo()
{
    A* p = new A();
    //do stuff
    delete p;
}
`````
Can be changed to
`````
void foo()
{
    std::unique_ptr<A> p = std::make_unique<A>();
    //do stuff
} <- delete will be called automatically after no references to p remain
`````

## How can they be instantiated?

To create a new instance we can use `std::make_unique` (or `make_shared`). This is the equivalent of calling `new`.

So, an instantiation like

`````
A* p = new A(*constructor parameters*);
`````
Becomes
`````
std::unique_ptr<A> p = std::make_unique<A>(*constructor parameters*);
`````

However, if we already have a raw pointer and want to convert it to a smart one, we need to use the creator method of the pointer.

`````
void foo(A* rawPointer)
{
    std::unique_ptr<A> uniquePtr = std::unique_ptr<A>(rawPointer);
}
`````
And idem for `shared_ptr`.

## Types of smart pointers

There are three types of smart pointers:

* Unique pointers: `std::unique_ptr`
* Shared pointers: `std::shared_ptr`
* Weak pointers: `std::weak_ptr`

### Unique pointers

Unique pointers, as their name suggests, are unique. This means that there can only exist one reference to it, and that is enforced by the compiler.

So, we can't do something like
`````
std::unique_ptr<A> p1, p2;
p1 = std::make_unique<A>();
p2 = p1; ❌ <- won't compile!
`````
What if we really want to do the above code? Well, we can't, but we can do something similar. We can change the ownership of the pointer:
`````
std::unique_ptr<A> p1, p2;
p1 = std::make_unique<A>();
p2 = std::move(p1); ✔️ <- now p2 has the reference and p1 is empty
`````

### Shared pointers

Shared pointers, unlike unique ones, can be referenced multiple times. So unlike before, we could do
`````
std::shared_ptr<A> p1, p2;
p1 = std::make_shared<A>();
p2 = p1; ✔️ <- OK!
`````
This works because, internally, the shared pointer has a counter of all references to it. When that counter reaches zero, it means the pointer is no longer used and the memory can be freed.

### Weak pointers

Weak pointers are a special type of shared pointers. For starters, there is no `make_weak` or anything similar. To create a weak pointer, we must use a shared pointer.
`````
std::shared_ptr<A> pS = std::make_shared<A>();
std::weak_ptr<A> pW = std::weak_ptr<A>(pS); <- constructor of weak_ptr
`````

Thankfully, there is an implicit conversion between shared and weak pointers, so the code above can be simplified to
`````
std::shared_ptr<A> pS = std::make_shared<A>();
std::weak_ptr<A> pW = pS; <- implicit conversion
`````

So, how are they different from regular old shared pointers? The key is that weak pointers don't increase the reference count that is stored in the shared pointer, so if the only references remaining are weak pointers, the memory will be deleted regardless.

This makes working with weak pointers a bit more finicky, because we don't know if the object inside still exists.

To check it, there are two ways. One option is to use `std::weak_ptr::expired`
`````
std::weak_ptr<A> pW;
...
if (pw->expired())
{
    //object has been deleted
}
else
{
    //object still exists
}
`````
Be wary of trusing `expired` blindly, since between one call to the pointer and another you can't know for sure if the memory still remains. This should not be a problem for single-threaded applications (like ours), but it's important to bear in mind.

The other way of checking if the pointer is valid is by using `std::weak_ptr::lock`, which will return a shared pointer. If the memory has not been freed yet, the shared pointer will hold a reference to the object; otherwise it will be empty. Using implicit conversion between shared pointers and booleans, we can use this to check the validity of the pointer.

`````
std::weak_ptr<A> pW;
...
std::shared_ptr<A> sharedFromWeak = pW.lock();
if (sharedFromWeak) <- implicit conversion to boolean, checks if the pointer is not empty
{
    //object still exists
}
else
{
    //object has been deleted
}
`````

So, which way is better? It depends on what we need. If we just want to know whether the pointer is valid or not, but **don't intend on making any calls to it**, using `std::weak_ptr::expired` is better. For example, we may want to remove an expired pointer from a vector, or maybe request a new pointer to another class. If, on the other hand, we want to **make calls to the object inside the pointer**, `std::weak_ptr::lock` is better, because it guarantees that the object won't be destroyed while we operate it, since we create a shared pointer and thus increase the reference count.

This is also why we can't do things like
`````
std::weak_ptr<A> pW;
...
pW->MethodOfA(); ❌ <- won't compile!
`````
We are forced to use a shared pointer for such things, since a weak pointer can't guarantee the object is still there. So, the above code should be rewritten to
`````
std::weak_ptr<A> pW;
...
pW.lock()->MethodOfA(); ✔️ <- OK!
`````

Lastly, we cannot assign `nullptr` to a weak pointer.
`````
std::weak_ptr<A> pW = nullptr; ❌ <- won't compile!
`````

Instead, the equivalent for a weak pointer would be to assign it to an empty (new) pointer.
`````
std::weak_ptr<A> pW = std::weak_ptr<A>(); <- empty pointer, the checks above will work
`````

## Can we still use raw pointers?

Yes! Ideally we shouldn't need to, but unlike shared pointers, who have weak pointers to "lend" their references without giving up ownership, unique pointers can't do such a thing (~~hopefully it will be added with a later version of the language~~). As we know, we can't return a unique pointer from a function since only one reference to it can exist at any given point (this is technically not true, but I'll get into more detail below, since it's not relevant for the explanation). Therefore, the only way to return a "lent" version of the unique pointer is by returning the raw pointer inside, by calling `unique_ptr::get`

`````
A* rawPointer;
std::unique_ptr<A> uniquePtr;
...
rawPointer = uniquePtr.get();
`````

However, it's very important to remember that, by using smart pointers, we relinquish ownership of the memory. In other words, it's the smart pointer that manages the memory, not us programmers. This causes two things:

1. We can never be sure that the memory is still valid, since the smart pointer might have deleted it. That means that those classes who store raw pointer members recieved from other classes must assume they don't own that pointer and check that it's not `nullptr` before operating with it.
2. **Never, ever, for any reason, should you delete a raw pointer**. If you do, the smart pointer will try to delete it anyway, leading to crashes.

### But why can't we return the unique pointer by reference?

We know we can't do something like the following:

```
class A
{
    std::unique_ptr<B> ptr;

    std::unique_ptr<B> GetPtr
    {
        return ptr; ❌ <- won't compile! we are trying to create a copy of a unique pointer, which is not allowed!
    }
}
```

However, we _could_ do the following:

```
class A
{
    std::unique_ptr<B> ptr;

    std::unique_ptr<B>& GetPtr
    {
        return ptr; ✔️ <- Compiles OK! We are returning a reference, not copying, so there's still only one reference!
    }
}
```

But, just like regular languages, programming languages have their [syntax and semantics](https://www.masterclass.com/articles/syntax-vs-semantics), which means that we can have syntactically correct statements (a code that compiles) that make no sense from a design / coding standard perspective. The code above is a case of that. By using unique pointers, we are establishing that the object containing the pointer is the **sole owner** of that memory; with the code above, we are violating this principle by allowing two objects to hold references to the same unique pointer, even if it's the same one and the compiler allows it. If both objects must own the memory, then it's most likely that the pointer needs to be shared instead of unique.

## Unique pointers and forward declarations

While shared and weak pointers are perfectly content with using incomplete types (what the compiler sees in a forward declaration), unique pointers put up more of a fight. But they nonetheless can be used with forward declarations.

Say you have the following header and source files:

`A.h`
`````
class B; <- forward declaration
class A
{
public:
    A() {};
    ~A() {};
    std::unique_ptr<B> pB;
}
`````

`A.cpp`
`````
#include "B.h"
`````

The above code won't compile, and will give an error saying the pointer does not know how to delete an incomplete type.

The reason for this is that the destructor (and sometimes the constructor, too) is inlined, so the "code" for it is generated before the `include` in the source file takes effect. Thus, the solution is to move the declaration to the source file.

The code would look like this:
`A.h`
`````
class B;
class A
{
public:
    A();
    ~A();
    std::unique_ptr<B> pB;
}
`````

`A.cpp`
`````
#include "B.h"
A::A() {};
A::~A() {};
`````

That's not limited to constructors and destructors, of course. Any call that creates a unique pointer, like `std::make_unique`, `std::unique_ptr` or `std::move`, can't be in the header file if the class it points to is forward-declared. The compiler will give an error along the lines of "_deletion of pointer to incomplete type_"; to fix it, as said, just move those operations to the source file. Other operations on the pointer, like calling `get` to access the raw pointer, are totally fine to be inlined though!

## FAQs

### How do I decide whether the pointer should be unique, shared or raw?

The best way to decide this is by thinking who owns that object; in other words, who determines its lifespan and when it should be deleted.

Generally this will lead to most things being unique pointers which will be accessed as raw (as discussed in the [raw pointers section](#Can-we-still-use-raw-pointers) of this page) by those objects that need them but **won't own them**. So, even if they use that reference, they must be mindful that it could be deleted at any point.

However, there are some cases in which an instance needs to be _shared_ by multiple objects; in such cases, shared pointers are the way to go. They indicate that a given object _shares_ ownership of the reference, and that memory will only be deleted when no references (shared pointers) to it remain.

Weak pointers are less commonly used, and in general it's better to think twice if they are really needed, but of course they have their uses. One of them is to break cycles between objects. Consider the following example:

```
class A
{
...
    std::shared_ptr<B> b;
}

class B
{
...
    std::shared_ptr<A> a;
}

a.b == b.a <- the objects hold references to each other
```

When can any of these objects be deleted? Well, once no references to them remain. But, if `a` holds a reference to `b` and viceversa, there will always be a reference, so the memory will never be freed, leading to memory leaks. In such cases, weak pointers can be used to break these cycles. However, always consider why these cycles happen, as they are generally indicative of design errors!

The other instance when they can be used is to hold a non-owning reference to a shared pointer, similiar to what we do with unique and raw pointers: the weak pointer will remain valid as long as there exist shared pointers referencing it.

### A dynamic/static pointer cast doesn't work!

In `ModuleResources`, when you request a resource, the pointer returned is to the parent class `Resource`, but that's probably not what you want. You want a `ResourceModel`, `ResourceMaterial` or whatever. So you will have to use a dynamic or static (you can read the [documentation](https://en.cppreference.com/w/cpp/memory/shared_ptr/pointer_cast) to see the diference between the two) pointer cast. It's just that easy! And now it's even easier with the cool and elegant method template, so you don't need to do any cast :)

But we've had some issues where these casts won't compile. If they don't, make sure you have all the `include`s set up properly, as it's the most likely cause.