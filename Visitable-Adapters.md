Types that don't inherit from your `Repository::VisitableImpl<..>`, like 
[`NonVisitable`] (https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-Visitables), 
can be adapted by an Adapter.
There are three kinds of Adapters predefined in the 
[`Repository`](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-which-Types-to-visit)
for convenience, but you can also specify your own
[`StoragePolicy`](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/StoragePolicy).

But the most suitable way is to use a [`Factory`](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Make-Visitable).

    #include "NonVisitable.h"
    #include "MyRepository.h"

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
    NonVisitable nv;
    auto pNV = std::make_shared<NonVisitable>();
    ...
    visitables.push_back(Visitable(new AdapterReference<NonVisitable>(nv)));
    visitables.push_back(Visitable(new AdapterWeak<NonVisitable>(pNV)));
    ...
    demoRunVisitor(visitor, visitables);
see also: [Application](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Application),
[demoSwitchCyclicAcyclic.cpp](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/blob/master/DemoApplication/VisitorApplication/src/DemoSwitchCyclicAcyclic.cpp)
and 
[`demoRunVisitors`](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Run-Visitors)