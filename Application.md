see DemoSwitchCyclicAcyclic.cpp

    using Visitable = Repository::Visitable;

    using SharedPointer = std::shared_ptr<Visitable>;
    using Visitables = std::vector<SharedPointer>;
   void demoSwitchCyclicAcyclic(){
	cout << "================================" << endl;
	std::cout << "==== demoSwitchCyclicAcyclic() ====" << std::endl;
	Visitables visitables;

	DemoVisitor visitor;
	NonVisitable nv;
	auto pNVWA = std::make_shared<NonVisitableWithAccessor>();

	visitables.push_back(SharedPointer(new E1));
	visitables.push_back(SharedPointer(new E2));
	visitables.push_back(SharedPointer(new E3));
	visitables.push_back(SharedPointer(new AdapterReference<NonVisitable>(nv)));
	visitables.push_back(SharedPointer(new AdapterWeak<NonVisitableWithAccessor>(pNVWA)));

	demoRunVisitor(visitor, visitables);
