    template<class LoggingPolicy, class BaseKind_, class ...Visitables>
    struct Repository{

    using Visitor =
        typename Cyclic::VisitorBase<LoggingPolicy, BaseKind_>::template
        implementsVisitor<Visitables...>;
    ...
