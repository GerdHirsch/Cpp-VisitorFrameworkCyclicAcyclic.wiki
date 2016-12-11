There are two classes declared in namespace `BaseKind` : 
`Default` and `Abstract`.
They are used to select special implementations of visitor base classes and can be seen
as abstract properties you want your visitors to have.

    namespace BaseKind{
    class Default;
    class Abstract;
    }