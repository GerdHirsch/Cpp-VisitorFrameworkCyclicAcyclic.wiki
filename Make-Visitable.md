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

    using Visitable = std::shared_ptr<Repository::Visitable>;
    using Visitables = std::vector<Visitable>;
	Visitables visitables;

	NonVisitable nv;
	auto pU = std::make_unique<NonVisitable>();
	auto pS = std::make_shared<int>(42);

	DemoVisitor visitor;

	// by Reference
	visitables.push_back(Factory::makeVisitable(nv));
	// by Value
	visitables.push_back(Factory::makeVisitable(NonVisitable()));
	visitables.push_back(Factory::makeVisitable(3.14));
	// by unique_ptr
	visitables.push_back(Factory::makeVisitable(std::move(pU) ));
	visitables.push_back(Factory::makeVisitable(std::make_unique<NonVisitable>() ));
	// by weak_ptr
	visitables.push_back(Factory::makeVisitable(pS));


	demoRunVisitor(visitor, visitables);

