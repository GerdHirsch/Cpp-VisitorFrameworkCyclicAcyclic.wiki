Types that don´t inherit from your `Repository::VisitableImpl<..>`, like `NonVisitable` below can be adapted by an Adapter.
There are two kinds of Adapters predefined in the `Repository` for convenience, but you can also specify your own
`StoragePolicy`.

    #include "NonVisitable.h"

    using SharedPointer = std::shared_ptr<Visitable>;
    using Visitables = std::vector<SharedPointer>;

    // example for userdefined StoragePolicy
    template<class Adaptee> 
    using MyAdapter = 
        Repository::VisitableAdapter<Adaptee, VisitorFramework::StorageByWeakpointer<Adaptee>>;

    // example for convenience Adapters
    template<class Adaptee>
    using AdapterWeak = Repository::AdapterByWeakpointer<Adaptee>;
    template<class Adaptee>
    using AdapterReference = Repository::AdapterByReference<Adaptee>;
    ...
    Visitables visitables;
    DemoVisitor visitor;
    
    NonVisitable nv;
    auto pNV = std::make_shared<NonVisitable>();
    ...
    visitables.push_back(SharedPointer(new AdapterWeak<NonVisitable>(pNV)));
    visitables.push_back(SharedPointer(new AdapterReference<NonVisitable>(nv)));
    ...
    demoRunVisitor(visitor, visitables);
[demoRunVisitors](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Run-Visitors)