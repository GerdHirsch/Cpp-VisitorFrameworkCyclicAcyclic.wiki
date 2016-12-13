[next](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Visitable-Adapters)

The Application defines the aliases `SharedPointer` and 
`Visitables`, 
defines some objects and runs the 
[`visitor`](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-Visitors) 
against the 
[`visitables`](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-Visitables)
in the container `visitables`.
 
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
see also DemoSwitchCyclicAcyclic.cpp

see also [demoRunVisitor](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Run-Visitors)

[next](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Visitable-Adapters)