## Debugging guidelines

3 basic things must be checked in our engine and I recommend clearing lib before doing this:

- The normal use of the engine, such as creating things, destroying them, moving them between parents, creating components, saving and that all this loads well.
Create objects with right click (with mesh), delete them, move them between parents, change a color or add a texture, if you have touched or created any component, create it,
save the scene, load it again and check that everything is fine including your component, especially your component. If your component is not saved in the scene, it does not exist in game and therefore it does not exist in the delivery.

- That our last VS scene is still loadable. (Especially if you've touched anything serialization, binaries, or resources)

- That our scene and functionalities in the game continue to be playable. Hit Play and check that nothing explodes.

Do you find a bug?
Go to Develop, repeat whatever you were testing to see if it explodes, if it works in develop and it doesn't in your branch, check your changes, it's probably something you do.
If it doesn't work in develop either, it's an error that we missed, please report it immediately.

## Naming conventions

- Variables and class members: [Camel Case or Low Camel Case](https://tinyurl.com/2s42wu3h)

- Classes and functions: [Pascal Case or Upper Camel Case](https://tinyurl.com/mt27c8ub)

## Indentation style

- Use Tabs to indent

- [Allman bracket Style](https://tinyurl.com/2tesmnas):

~~~
while (x == y)
{
    something();
    somethingelse();
}
~~~

## Column limit

- 120 column limit

- If you need to break a line in order to not go over the limit, make sure to indent it

❌ Wrong:

~~~
unsigned int VeryLongMethodHeader (const std::shared_ptr<VeryLongClassName>& myObject, const float4x4& myMatrix, bool& outputBoolean) const;
                                                                                                                         ↑
                                                                                                                         column 120
~~~

✔️ Correct:

~~~
unsigned int VeryLongMethodHeader (const std::shared_ptr<VeryLongClassName>& myObject, const float4x4& myMatrix,
    bool& outputBoolean) const;
~~~

✔️✔️ Even better:

~~~
unsigned int VeryLongMethodHeader (const std::shared_ptr<VeryLongClassName>& myObject,
                                   const float4x4& myMatrix,
                                   bool& outputBoolean) const;
~~~

## Inlining of functions

- Try to detect when a function can be inlined in order to improve performace

- When inlining the function, don't declare it inside the class body to avoid cluttering it

❌ Wrong:

~~~
class MyClass
{
    int GetValue() const
    {
        return value;
    }
};
~~~

✔️ Correct:

~~~
class MyClass
{
    int GetValue() const;
};

inline int MyClass::GetValue() const
{
    return value;
}
~~~

## Constructors and destructors

### Where to place them

- In order to reduce the size of the compiled code, try to place the constructors and destructors of a class in the source file, rather than inlining them

❌ Wrong:

- **Header file**
~~~
class MyClass
{
    MyClass();
};

inline MyClass::MyClass()
{
    //constructor code
}
~~~

✔️ Correct:

- **Header file**
~~~
class MyClass
{
    MyClass();
};
~~~
- **Source file**
~~~
MyClass::MyClass()
{
    //constructor code
}
~~~

### Initializer lists

- Avoid initializing class members inside the body of the constructor. Instead, use initializer lists

❌ Wrong:

- **Header file**
~~~
class MyClass
{
    MyClass(int a, int b);

    int a, b, c;
};
~~~
- **Source file**
~~~
MyClass::MyClass(int a, int b)
{
    this->a = a;
    this->b = b;
    this->c = 0;
}
~~~

✔️ Correct:

- **Header file**
~~~
class MyClass
{
    MyClass(int a, int b);

    int a, b, c;
};
~~~
- **Source file**
~~~
MyClass::MyClass(int a, int b) : a(a), b(b), c(0)
{
}
~~~

#### Explanation

When the constructor is called, the members of the class are initialized with default values before the body of the function is executed. That means that it will perform two writes to memory: the default initialization and the assignment we wrote. By using this initializer lists, we avoid this default initialization, thus cutting the writes in half.

[Here's a link to the C++ documentation with a more in-depth explanation](https://en.cppreference.com/w/cpp/language/constructor)

## GitHub

### Branches

- The `main` branch is only updated when a release is made. Therefore, it has the code of the most recent release. No one can push directly to it, and only producers can approve pull requests onto it
- The `development` branch has the most recent **functional** code - anything pushed there must compile and not cause any crashes. No one can push directly to it, and only producers and leads can approve pull requests onto it
- Each team will have a main branch that the leads will manage as they see fit. These are the only branches from which pull requests to `develop` can be made
- The sub-branches of each team can also be manage as the team wishes, be it having a branch by team member, by functionality, etc. To approve a pull request onto the main branch of the team it's recommended that at least two team members review it

### Commit conventions

~~~
<type> [Optional Scope]: Description 
[Optional body]
[Optional footer(s)]
~~~

- Example:

~~~
feat: Add Camera Rotation
~~~
or
~~~
feat[Camera]: Add Camera Rotation
~~~

- \<type\>

    - **feat:** new feature for the user, not a new feature for build script

    - **fix:** bug fix for the user, not a fix to a build script

    - **docs:** changes to the documentation

    - **style:** formatting, missing semi colons, etc; no production code change

    - **refactor:** refactoring production code, eg. renaming a variable

    - **test:** adding missing tests, refactoring tests; no production code change

    - **chore:** updating grunt tasks etc; no production code change, eg. Updating dependencies

    - **perf:** a code change that improves performance

    - **revert:** revert commits, add a footer that references the commits SHAs that are being reverted

- If something is work in progress (unfinished tasks or non-compiling code), mark it as such, for example:

~~~
feat[WIP]: Async importing
~~~
or
~~~
feat[WindowFileBrowser][WIP]: Async importing
~~~

- Commits marked as work in progress should never be the last commit in a pull request, especially when merging onto `develop` and `main`

### Pull request conventions

- When creating a pull request, name it following the commit conventions and try to write a meaningful description

- As stated in the [Branches section](#Branches), only producers and leads can approve merges onto `develop` and only producers onto `main`

- At least two people should review a pull request, one of them being the team lead

- When reviewing a pull request, look not only for coding errors, but also for code that does not follow these programming rules

- After a pull request is approved, delete the merged branch if possible to avoid having a lot of stale branches

### Issues

- When encountering bugs or thinking of features that could improve our project, create an issue in this repository and tag it accordingly
