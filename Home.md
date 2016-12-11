Welcome to the Cpp-VisitorFrameworkCyclicAcyclic wiki!

You will find an Example in DemoApplication and a brief introduction here: [CyclicAcyclicExample](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/CyclicAcyclicExample)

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
