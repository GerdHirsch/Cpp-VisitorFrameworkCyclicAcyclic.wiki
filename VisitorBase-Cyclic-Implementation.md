    template<class LoggingPolicy, class BaseKind_, class ...Visitables>
    struct Repository{

    using Visitor =
        typename Cyclic::VisitorBase<LoggingPolicy, BaseKind_>::template
        implementsVisitor<Visitables...>;
    ...
    };

    
    template<class LoggingPolicy_, class = BaseKind::Abstract>
    struct VisitorBase{
        template<class ...Visitables>
        using implementsVisitor = Cyclic::InheritFromAbstract<Visitables...>;
    };
    template<class LoggingPolicy_>
    struct VisitorBase<LoggingPolicy_, BaseKind::Default>{
        template<class ...Visitables>
        using implementsVisitor = Cyclic::InheritFromDefault<LoggingPolicy_, Visitables...>;
    };