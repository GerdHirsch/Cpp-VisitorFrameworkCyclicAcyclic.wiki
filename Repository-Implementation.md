The `Repository` is a template, that generates basetypes for `Visitors` and `Visitables` to inherit from,
and Adapters for NonVisitable types.
For this purpose it needs to know the types to be visited and their properties, storing it and forward the properties to its inner templates.

    template<class LoggingPolicy, class BaseKind_, class ...Visitables>
    struct Repository{
    //=================================================================
    // Visitors
    //=================================================================
        using Visitor = 
        using VisitorBase = 

        template<class ...ToVisit>
        using visits = 
    //=================================================================
    // Visitables
    //=================================================================
        using Visitable = 

        template<class ConcreteVisitable>
        using VisitableImpl = 
            Cyclic::VisitableImpl<ConcreteVisitable, VisitorBase, LoggingPolicy>;
    //=================================================================
    // VisitableAdapters
    //=================================================================
        template<class Adaptee, class StoragePolicy>
        using VisitableAdapter =

        // Convenience Interfaces
        template<class Adaptee>
        using AdapterByWeakpointer =

        template<class Adaptee>
        using AdapterByReference =
    };

