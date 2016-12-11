There are two classes declared in namespace `BaseKind` : 
`Default` and `Abstract`.
They are used to select special implementations of visitor base classes in your [`Repository`]
(https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-which-Types-to-visit)
and can be seen
as abstract properties you want your visitors to have.

see also: [Repository](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-which-Types-to-visit)

    namespace BaseKind{
    class Default;
    class Abstract;
    }
With `BaseKind::Default`, a default method for `visit(..)` is generated which uses
the specified DefaultPolicy. This is useful if you want to extend the list of 
types to be visited without changing all Visitors!

With `BaseKind::Abstract`, the visit methods will be pure virtual functions:

`void visit(Elementtype&) = 0;`

If your Visitor classes don't provide for all element types a visit method, they will be abstract classes.