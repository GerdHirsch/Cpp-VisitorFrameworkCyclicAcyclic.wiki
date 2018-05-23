# Purpose
Purpose of this framework is to define a **Single Point of Decision** **(SPoD)**
for all **general properties of a visitor** implementation. This means, you can change
the properties of your visitors and your visitables at one point in your code
without changing any other part but you must recompile your classes depending 
on their Repository.


You will find the complete example in folder 
[DemoApplication](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/tree/master/DemoApplication/VisitorApplication/src),
with an [Output](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/blob/master/DemoApplication/VisitorApplication/Output.txt)
of the application 
and a brief introduction in [Example](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/CyclicAcyclicExample).
## Net Effect
Your classes don't have to be derived from any base class, just adapt it and extend it noninvasive with the ability to be visited as shown 
[here](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Make-Visitable).


## General Properties to be defined for visitors
This is a Framework for the Visitor Pattern to switch 

between Cyclic/Acyclic [Visitors](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Visitor-Pattern)

between **default** and **abstract** implementation of Visitor::visit  

between different **DefaultPolicies** for Visitor::visit(..) and Visitables::accept(..)

and provides **Adapters** for NonVisitables with different **StoragePolicies** (by value, by reference, by std::weak_ptr and by std::unique_ptr as Defaults)

## hooks
Application specific template specialization is used to realize specific Logging
for Elements and Adapters

inner class Visitable::Accessor to access private Visitable elements.
see [Accessor](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Accessor)

## tests
tests are written with 
[CUTE](http://cute-test.com/) 
and can be found in 
[VisitorTestCute](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/tree/master/VisitorTestCute)