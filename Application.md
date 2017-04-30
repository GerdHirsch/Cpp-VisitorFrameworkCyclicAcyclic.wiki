[next](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Visitable-Adapters)

The Application below defines the aliases `Visitable` and 
`Visitables`, 
defines some objects and runs the 
[`visitor`](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-Visitors) 
against the 
[`visitable`s](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-Visitables)
in the container `visitables`.
 
    using Visitable = std::shared_ptr<Repository::Visitable>;
    using Visitables = std::vector<Visitable>;

    void demoSwitchCyclicAcyclic(){
        Visitables visitables;

        DemoVisitor visitor;

        visitables.push_back(Visitable(new E1));
        ...
        visitables.push_back(Visitable(new E3));

        demoRunVisitor(visitor, visitables);
    }
see also [DemoSwitchCyclicAcyclic.cpp](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/blob/master/DemoApplication/VisitorApplication/src/DemoSwitchCyclicAcyclic.cpp)

see also [demoRunVisitor](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Run-Visitors)

[next](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Visitable-Adapters)