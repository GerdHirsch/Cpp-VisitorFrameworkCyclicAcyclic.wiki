Types that don´t inherit from your Repository, like `NonVisitable` below can be adapted by an Adapter.

    #include "NonVisitable.h"

    using SharedPointer = std::shared_ptr<Visitable>;

    template<class Adaptee>
    using AdapterWeak = Repository::AdapterByWeakpointer<Adaptee>;
    template<class Adaptee>
    using AdapterReference = Repository::AdapterByReference<Adaptee>;
    ...
    DemoVisitor visitor;
    
    NonVisitable nv;
    auto pNV = std::make_shared<NonVisitable>();
    ...
    visitables.push_back(SharedPointer(new AdapterWeak<NonVisitable>(pNV)));
    visitables.push_back(SharedPointer(new AdapterReference<NonVisitable>(nv)));
    ...
    demoRunVisitor(visitor, visitables);