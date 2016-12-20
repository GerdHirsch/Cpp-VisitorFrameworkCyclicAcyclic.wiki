If you've choosen `BaseKind::Default`, the `DefaultPolicy` is used to implement the
default methods for `visit(..)`.
There are some `DefaultPolicies` defined in DefaultPolicy.h

    namespace VisitorFramework{
    struct EmptyLoggingPolicy{
        // called from Acyclic Visitable accept, if a visitor don't implement the specific VisitorInterface for the type.
        template<class Visitable, class Visitor>
        static void logNotAccepted(Visitable const& visitable, Visitor const& visitor){/*empty*/}
        //called from the default visit method, if a visitor don't implement a visit method with the matching signature.
        template<class Visitable, class Visitor>
        static void logNotVisited(Visitable const& visitable, Visitor const& visitor){}
        template<class Visitable, class Visitor>
        static void logAccepted(Visitable const& visitable, Visitor const& visitor){}
        template<class Visitable, class Visitor>
        static void logInvalidVisitable(Visitable const& visitable, Visitor const& visitor){}
    };
    struct StdOutLoggingPolicy{ /* method signatures as above */ };
    }

You can define your own DefaultPolicy and delegate the function calls to Element specific Functions, choosen at
compile-time, cause the concrete type is known inside of the function.