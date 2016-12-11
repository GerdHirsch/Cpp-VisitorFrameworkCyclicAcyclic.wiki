## Defining Visitables
see also SwitchCyclicAcyclicVisitables.h 

    #include "MyRepository.h"
    class E1 : public Repository::VisitableImpl<E1>
    {
    public:
	std::string toString() const { return "E1"; }
    };
    