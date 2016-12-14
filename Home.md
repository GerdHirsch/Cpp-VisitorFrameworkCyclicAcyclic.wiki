#Purpose
Purpose of this framework is to define a **single point of decision** **(SPOD)**
for all general properties of a visitor implementation.

You will find the complete example in folder DemoApplication and a brief introduction in [CyclicAcyclicExample](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/CyclicAcyclicExample).

##General Properties to be defined for visitors
This is a Framework for the Visitor Pattern to switch 

between Cyclic/Acyclic Visitors

between default and abstract implementation of Visitor::visit  

between different DefaultPolicies for Visitor::visit(..) and Visitables::accept(..)

and Adapters for NonVisitables with different StoragePolicies (ByReference, ByWeakpointer as Defaults)

##hooks
Application spezific template spezialization is used to realize spezific Logging
for Elements and Adapters
