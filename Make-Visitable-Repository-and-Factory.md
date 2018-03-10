This is the definition of the Repository and the Factory of the
[NonVisitableExample](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Make-Visitable).

    class NonVisitable;
    using typelist = VisitorFramework::Typelist< NonVisitable, int, double>;

    //CAR = CyclicAcyclicRepository
    namespace CAR = VisitorFramework::Cyclic;
    using Repository = CAR::Repository
    <
        VisitorFramework::StdOutLoggingPolicy,
        BaseKind::Default,
        typelist
    >;
    using Factory = VisitorFramework::VisitableFactory<Repository>;

    using Visitable = std::shared_ptr<Repository::Visitable>;
    using Visitables = std::vector<Visitable>;