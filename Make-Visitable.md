Extend your classes non invasiv with the property "Visitable"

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