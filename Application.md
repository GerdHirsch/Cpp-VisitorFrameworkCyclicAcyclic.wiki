[next](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Visitable-Adapters)

see also DemoSwitchCyclicAcyclic.cpp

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
see also [demoRunVisitor](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Run-Visitors)

[next](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Visitable-Adapters)