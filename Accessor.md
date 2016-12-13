To give special access to the visitors, a Visitable can define an inner `class Accessor{...};`

    class NonVisitableWithAccessor{
    public:

        std::string toString() const {...}

        class Accessor{
        protected:
            static void setData(this_type& This, std::string data){
                 This.data = data;
            }
            static std::string getData(this_type& This){
                 return This.data;
            }
         };
    private:
        std::string data;
    };
Acyclic Visitors inherit protected from these `Accessor`s and therefore are able to use the static interface inside of the `visit(..)` methods, no matter whether the type inherits from `Repository::VisitableImpl<..>` or not.