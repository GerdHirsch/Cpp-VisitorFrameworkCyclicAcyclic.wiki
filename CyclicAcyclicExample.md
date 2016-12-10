# Cyclic / Acyclic Example
No matter whether you want to switch between Cyclic and Acyclic or not, you have to do the same things:

## Defining which Elements to visit
see also DemoApplication VisitorApplication/src/SwitchCyclicAcyclicRepository.h
Create a Header MyRepository.h with the following definitions.

### just define a List of Types you want to visit:
    
    #include<visitor/cyclic/Repository.h>
    #include<visitor/acyclic/Repository.h>

    class E1; class E2;
    using typelist = VisitorFramework::Typelist<E1, E2>;

### and define a Repository:

    //shortcut for a long namespace
    namespace CAR = VisitorFramework::Cyclic;

    using Repository = CAR::Repository
    <
      VisitorFramework::EmptyLoggingPolicy, // logs nothing
      BaseKind::Abstract, // no default methods
      typelist // the types you want to visit
    >;

## Defining Visitables
see also SwitchCyclicAcyclicVisitables.h

    #include "MyRepository.h"
    class E1 : public Repository::VisitableImpl<E1>
    {
    public:
	std::string toString() const { return "E1"; }
    };
    