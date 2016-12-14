The Repository generates the application specific visitor base 
with the parameters, the repository is created: `using Visitor = `.

`Cyclic::VisitorBase` is the switch between abstract and default implementations
for `visit(..)` which are generated via the inner `template implementsVisitor<Visitables...>`.


    template<class LoggingPolicy, class BaseKind_, class ...Visitables>
    struct Repository{

    using Visitor =
        typename Cyclic::VisitorBase<LoggingPolicy, BaseKind_>::template
        implementsVisitor<Visitables...>;
    ...
    };
The switch been abstract and default implementation

    namespace Cyclic{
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
    }