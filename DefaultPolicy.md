If you´ve choosen `BaseKind::Default`, the `DefaultPolicy` is used to implement the
default methods for `visit(..)`
There are some `DefaultPolicies` defined in DefaultPolicy.h

    namespace VisitorFramework{
    struct EmptyLoggingPolicy{
        template<class Visitable, class Visitor>
        static void logNotAccepted(Visitable const& visitable, Visitor const& visitor){/*empty*/}
        template<class Visitable, class Visitor>
        static void logNotVisited(Visitable const& visitable, Visitor const& visitor){}
        template<class Visitable, class Visitor>
        static void logAccepted(Visitable const& visitable, Visitor const& visitor){}
    };
    struct StdOutLoggingPolicy{ /* method signatures as above */ };
    }
you can define your own DefaultPolicy and delegate the function calls to Element specific Functions.