Types that don´t inherit from your Repository, like NonVisitable below can be adapted by an Adapter.

    using SharedPointer = std::shared_ptr<Visitable>;

    template<class Adaptee>
    using AdapterWeak = Repository::AdapterByWeakpointer<Adaptee>;
    ....
    NonVisitable nv;
    auto pNV = std::make_shared<NonVisitable>();
    ....
    visitables.push_back(SharedPointer(new AdapterWeak <NonVisitable>(pNV)));