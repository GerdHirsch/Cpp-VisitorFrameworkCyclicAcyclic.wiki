[next](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-Visitors)

see also SwitchCyclicAcyclicVisitables.h 

    #include "MyRepository.h"
    class E1 : public Repository::VisitableImpl<E1>
    {
    public:
        void operation() {...}
        std::string toString() const { return "E1"; }
    };

    class NonVisitable{
    public:
        int someOperation(){...}
        std::string toString() const { return "NonVisitable"; }
    };
  
[next](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-Visitors)  