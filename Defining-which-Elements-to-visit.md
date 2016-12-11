see also DemoApplication VisitorApplication/src/SwitchCyclicAcyclicRepository.h

switch betwenn cyclic and acyclic in Header SwitchCyclicAcyclicRepository.h by exchanging 
VF::Cyclic::Repository with VF::Acyclic::Repository

Create a Header MyRepository.h with the following definitions.

## just define a List of Types you want to visit:
    
    #include<visitor/cyclic/Repository.h>
    #include<visitor/acyclic/Repository.h>

    class E1; class E2;
    using typelist = VisitorFramework::Typelist<E1, E2>;

## and define a Repository:

    //shortcut for a long namespace
    namespace CAR = VisitorFramework::Cyclic;

    using Repository = CAR::Repository
    <
      VisitorFramework::EmptyLoggingPolicy, // logs nothing
      BaseKind::Abstract, // no default methods
      typelist // the types you want to visit
    >;

