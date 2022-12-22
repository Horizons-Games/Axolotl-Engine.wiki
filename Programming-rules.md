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
unsigned int VeryLongMethodHeader (const std::shared_ptr<VeryLongClassName> myObject, const float4x4& myMatrix, bool& outputBoolean) const;
                                                                                                                        ↑
                                                                                                                        column 120
~~~

✔️ Correct:

~~~
unsigned int VeryLongMethodHeader (const std::shared_ptr<VeryLongClassName> myObject, const float4x4& myMatrix,
    bool& outputBoolean) const;
~~~

✔️✔️ Even better:

~~~
unsigned int VeryLongMethodHeader (const std::shared_ptr<VeryLongClassName> myObject,
                                   const float4x4& myMatrix,
                                   bool& outputBoolean) const;
~~~

## Inlining of functions

- Try to detect when a function can be inlined in order to improve performace

- When inlining the function, don't declare it inside the class body to avoid cluttering it.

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

## GitHub

- Info:

    - Main -> Development -> 5 branches, one for team -> feature branches

    - Each "master" branch has feature branches and the "team leader" is the one who is responsible to merge each branch into Develop.
    Merge into develop each week.

- Commit conventions:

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
