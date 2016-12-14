The Repository generates the application specific visitor base 
with the parameters, the repository is created: `using Visitor = `.


    template<class LoggingPolicy, class BaseKind_, class ...Visitables>
    struct Repository{

	//=================================================================
	// Visitables
	//=================================================================
	using Visitable = Cyclic::Visitable<VisitorBase>;

	template<class ConcreteVisitable>
	using VisitableImpl =
			Cyclic::VisitableImpl<ConcreteVisitable, VisitorBase, LoggingPolicy>;
    ...
    };
`Cyclic::SwitchBaseKind` is the switch between abstract and default implementations
for `visit(..)` which are generated via the inner `template implementsVisitor<Visitables...>`.
The inner template delegates to a template in `namespace Cyclic` `InheritFrom...`.