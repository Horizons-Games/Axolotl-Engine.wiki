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
std::weak_ptr<A> sharedFromWeak = pW.lock();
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

Short answer: no. The long answer is that, by using smart pointers, we relinquish ownership and control of the memory. So, even if we can do something like
`````
A* rawPointer;
std::unique_ptr<A> uniquePtr;
...
rawPointer = uniquePtr.get();
`````

The smart pointer still manages that memory, so when no references to it remain, it will still free it. Then, the raw pointer in the example above would become `nullptr`, leading to bugs that can be hard to find. So try to **always** use smart pointers when you can!

## Unique poinetrs and forward declarations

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

## FAQs

### How do I decide whether the pointer should be unique or shared?

That's easy, because the compiler won't allow you to use a unique pointer in cases where it should be shared.

For starters, always try to make the pointer unique when you can. But remember that unique pointers can only be referenced once, so we can't do things like getters for members of the class that are unique (without using `std::move`), or store named references to elements of a collection (like we do in `Application`):
`````
std::vector<std::shared_ptr<Module> > modules;
...
modules.push_back(window = std::make_shared<ModuleWindow>()); <- the pointer has two references: "window" and "modules[i]"
`````

Notice that if we were to use unique pointers in the example above it won't compile, since we are assigning two references, which we saw was not allowed in the [unique pointers section](#Unique-pointers) of this page.
`````
std::vector<std::unique_ptr<Module> > modules;
...
modules.push_back(window = std::make_unique<ModuleWindow>()); ❌ <- won't compile! it's the same as doing p1 = p2
`````

Summing up: if the pointer is for internal use of the class (won't be needed outside) and can have only one reference, make it unique; otherwise it needs to be shared. But don't worry too much, because the compiler won't allow you to mess up!

Weak pointers are a bit more tricky. Thankfully, they are less commonly used, but they nonetheless are very useful in particular cases. In our engine, for example, the references to the `Resources` in the `Components` are weak pointers. This makes it so, when the resource is removed from the resource list of `ModuleResources` (because the user has deleted or modified its asset file), no references should remain and the memory will be freed. Then, the `Component` notices that the pointer has been deleted, and updates the `Resource`.

Generally, though, we can use shared pointers, but it's important to think of the usefulness of the weak ones!

### A dynamic/static pointer cast doesn't work!

In `ModuleResources`, when you request a resource, the pointer returned is to the parent class `Resource`, but that's probably not what you want. You want a `ResourceModel`, `ResourceMaterial` or whatever. So you will have to use a dynamic or static (you can read the [documentation](https://en.cppreference.com/w/cpp/memory/shared_ptr/pointer_cast) to see the diference between the two) pointer cast. It's just that easy!

But we've had some issues where these casts won't compile. If they don't, make sure you have all the `include`s set up properly, as it's the most likely cause.