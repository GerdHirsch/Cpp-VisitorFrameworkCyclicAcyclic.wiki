The Repository generates the application specific Adapters with the parameters, 
the repository is created: `using AdapterWeakpointer = `.

    
    template<class LoggingPolicy, class BaseKind_, class ...Visitables>
    struct Repository{
    using VisitorBase = ...
    ...


    template
	<
		class Adaptee,
		class StoragePolicy,
		class LoggingPolicy,
		class VisitorBase
	>
    struct VisitableAdapter :
	VisitableImpl<
		Adaptee,
		VisitorBase,
		LoggingPolicy,
		VisitableAdapter<Adaptee, StoragePolicy, LoggingPolicy, VisitorBase>>,
	StoragePolicy
    {
	using StorageType = typename StoragePolicy::StorageType;
	using ReturnType = typename StoragePolicy::ReturnType;
	using ConstReturnType = typename StoragePolicy::ConstReturnType;

	VisitableAdapter(StorageType element): StoragePolicy(element){}

	ReturnType getVisitable() { return this->get(); }
	ConstReturnType getVisitable() const { return this->get(); }

	std::string toString() const {
		std::string message("CyclicAdapter::");
		message += this->getVisitable()->toString();
		return message;
	}
    };