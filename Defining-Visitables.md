[next](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-Visitors)

Create a Header for each Type you want to make visitable, and let it inherit from
`Repository::VisitableImpl<..>`.

    #include "MyRepository.h"
    class E1 : public Repository::VisitableImpl<E1>
    {
    public:
        void operation() {...}
        std::string toString() const { return "E1"; }
    };
Types that don't inherit from your Repository, like `NonVisitable` below can be adapted by an [Adapter](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Visitable-Adapters).

    class NonVisitable{
    public:
        int someOperation(){...}
        std::string toString() const { return "NonVisitable"; }
    };
  

see also [SwitchCyclicAcyclicVisitables.h ](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/blob/master/DemoApplication/VisitorApplication/src/SwitchCyclicAcyclicVisitables.h)

[next](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-Visitors)  