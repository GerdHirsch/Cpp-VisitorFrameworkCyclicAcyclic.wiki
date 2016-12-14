The `Repository` is a template, that generates basetypes for `Visitors` and `Visitables` to inherit from. 
For this purpose it needs to know the properties the types should have, storing it and provide it to its 
inner templates.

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

