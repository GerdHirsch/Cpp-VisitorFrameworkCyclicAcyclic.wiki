see DemoSwitchCyclicAcyclic.cpp

    using SharedPointer = std::shared_ptr<Repository::Visitable>;
    using Visitables = std::vector<SharedPointer>;

    void demoSwitchCyclicAcyclic(){
        Visitables visitables;

        DemoVisitor visitor;

        visitables.push_back(SharedPointer(new E1));
        ...
        visitables.push_back(SharedPointer(new E3));

        demoRunVisitor(visitor, visitables);
    }