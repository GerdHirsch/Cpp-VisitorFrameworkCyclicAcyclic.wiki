#Acyclic
    
    struct Visitor{
        virtual ~Visitor(){}
        virtual std::string toString() const = 0;
    };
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