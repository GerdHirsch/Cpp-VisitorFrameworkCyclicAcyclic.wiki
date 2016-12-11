[next](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-Visitables)

Create a Header MyRepository.h with the following definitions:

## just define a List of Types you want to visit:
    
    #include<visitor/cyclic/Repository.h>
    #include<visitor/acyclic/Repository.h>

    class E1; class E2; class NonVisitable;
    using typelist = VisitorFramework::Typelist<E1, E2, NonVisitable>;

## and define a Repository:

    //shortcut for CyclicAcyclicRepository
    //namespace CAR = VisitorFramework::Cyclic;
    namespace CAR = VisitorFramework::Acyclic;

    using Repository = CAR::Repository
    <
      VisitorFramework::EmptyLoggingPolicy, // logs nothing
      BaseKind::Abstract, // no default methods
      typelist // the types you want to visit
    >;
switch betwenn cyclic and acyclic by exchanging `namespace CAR = `.

With `BaseKind::Default`, a default method for `visit(..)` is generated which uses
the specified DefaultPolicy. This is useful if you want to extend the list of 
types to be visited without changing all Visitors!

You can also specifiy the list of types as an argument instead of `typelist`.

see also DemoApplication VisitorApplication/src/SwitchCyclicAcyclicRepository.h

[next](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-Visitables)
