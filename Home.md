Welcome to the Cpp-VisitorFrameworkCyclicAcyclic wiki!

#Cpp-VisitorTemplateCyclicAcyclic

A Framework for the Visitor Pattern to switch 

between Cyclic/Acyclic Visitors

between default and abstract implementation of Visitor::visit  

between different LoggingPolicies for Visior::visit(..) and Visitables::accept(..)

and Adapters for NonVisitables with different StoragePolicies (ByReference, ByWeakPointer, BySharedPointer as Defaults)

switch betwenn cyclic and acyclic in Header SwitchCyclicAcyclicRepository.h by exchanging

VF::Cyclic::Repository with VF::Acyclic::Repository

##hooks
Application spezific template spezialization is used to realize spezific Logging
for Elements and Adapters
