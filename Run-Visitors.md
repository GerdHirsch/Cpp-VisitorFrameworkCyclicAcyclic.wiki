Defined in DemoRunVisitor.cpp

    template<class Visitor, class Visitables>
    inline
    void demoRunVisitor(Visitor& visitor, Visitables& visitables){
        std::cout << std::endl << "==== " << visitor.toString() << " ====" << std::endl;
        std::for_each
        (    visitables.begin(), visitables.end(),
            [&visitor](auto& visitable){
                std::cout << "---" << std::endl;
                visitable->accept(visitor);
            }
        );

        std::cout << std::endl << "==== " << visitor.toString() << " ====" << std::endl;
    }
see also: [Application](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Application)