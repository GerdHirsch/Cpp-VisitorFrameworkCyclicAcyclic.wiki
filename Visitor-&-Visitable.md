#Acyclic
Acyclic Visitor base is the pure abstract empty class Visitor
for all Visitables, no matter to which familiy of Visitables
they belong to.

    struct Visitor{
        virtual ~Visitor(){}
        virtual std::string toString() const = 0;
    };
class Visitor is just needed to declare the signature
of `accept(Visitor&)`.

    class Visitable
    {
    public:
        virtual ~Visitable(){};
        virtual void accept(Visitor& visitor) = 0;
        virtual std::string toString() const = 0;
    };
#Cyclic

    template<class VisitorBase>
    class Visitable
    {
     public:
        virtual ~Visitable(){};
        virtual void accept(VisitorBase& visitor) = 0;
        virtual std::string toString() const = 0;
    };