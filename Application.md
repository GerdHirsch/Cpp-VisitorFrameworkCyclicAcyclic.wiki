see DemoSwitchCyclicAcyclic.cpp

    using Visitable = Repository::Visitable;

    using SharedPointer = std::shared_ptr<Visitable>;
    using Visitables = std::vector<SharedPointer>;
    void demoSwitchCyclicAcyclic(){
        Visitables visitables;

        DemoVisitor visitor;
        NonVisitable nv;
        auto pNVWA = std::make_shared<NonVisitableWithAccessor>();

        visitables.push_back(SharedPointer(new E1));
        ...
        visitables.push_back(SharedPointer(new E3));

        demoRunVisitor(visitor, visitables);
    }