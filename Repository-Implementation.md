The Repository is the single point of decision **(SPoD)** to choose the properties you want for your implementation.
The technique  used is a template as a Repository of properties which provide an unique and easy to use API.
The `Repository` generates basetypes for `Visitors` and `Visitables` to inherit from,
and Adapters for NonVisitable types.
For this purpose it needs to know the types to be visited and their properties, storing it and forward the properties to its inner templates.

It is the "Facade" to the different templates in the namespaces Cyclic and Acyclic.
Switch between different implementations by choosing `Cyclic::Repository` or `Acyclic::Repository`.

    namespace Cyclic{
    template<class LoggingPolicy, class BaseKind_, class ...Visitables>
    struct Repository{
    //=================================================================
    // Visitors
    //=================================================================
        using Visitor = 
            typename Cyclic::SwitchBaseKind<LoggingPolicy, BaseKind_>
                ::template implementsVisitor<Visitables...>;
        using VisitorBase = Visitor;
        /**
         * Interface compatibility with Acyclic Repository
         */
        template<class ...ToVisit>
        struct visits : VisitorBase{};

        template<class ...ToVisit>
        struct visits<VisitorFramework::Typelist<ToVisit...>>
        // delegates to primary DRY Principle
        : visits<ToVisit...>{};
    //=================================================================
    // Visitables
    //=================================================================
        using Visitable = Cyclic::Visitable<VisitorBase>;

        template<class ConcreteVisitable>
        using VisitableImpl = 
            Cyclic::VisitableImpl<ConcreteVisitable, VisitorBase, LoggingPolicy>;
    //=================================================================
    // VisitableAdapters
    //=================================================================
        template<class Adaptee, class StoragePolicy>
        using VisitableAdapter = 
            Cyclic::VisitableAdapter<Adaptee, StoragePolicy, LoggingPolicy, VisitorBase>;

        // Convenience Interfaces
        template<class Adaptee>
        using AdapterByWeakpointer = VisitableAdapter<Adaptee, StorageByWeakpointer<Adaptee>>;

        template<class Adaptee>
        using AdapterByReference = VisitableAdapter<Adaptee, StorageByReference<Adaptee>>;
    };
    } // end namespace

