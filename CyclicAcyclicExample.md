# Cyclic / Acyclic Example
No matter whether you want to switch between Cyclic and Acyclic or not, you have to do the same things:

## Defining which Elements to visit
see also DemoApplication VisitorApplication/src/SwitchCyclicAcyclicRepository.h

just define a List of Types you want to visit:
    
    class E1; class E2;
    using typelist = VisitorFramework::Typelist<E1, E2>;

and define a Repository:

    //shortcut for a long namespace
    namespace CAR = VisitorFramework::Cyclic;

    using Repository = CAR::Repository
    <
      VisitorFramework::EmptyLoggingPolicy, // logs nothing
      BaseKind::Abstract,
      typelist
    >;