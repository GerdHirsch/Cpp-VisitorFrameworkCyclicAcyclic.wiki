Typelist is a non defined template, just to specialize another template: 

    template<class ...Types>
    struct Typelist;

For example, the Repository can be used with a typelist, because of specialization:
    
    template<class ...ToVisit>
    struct visits : VisitorBase{};

    template<class ...ToVisit>
    struct visits<VisitorFramework::Typelist<ToVisit...>>
    // delegates to primary DRY Principle
    : visits<ToVisit...>{};
    
    