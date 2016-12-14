The Repository is the single point of decision **(SPoD)** to choose the properties you want for your implementation.
The technique  used is a template as a Repository of properties which provide an unique and easy to use API.
The `Repository` generates basetypes for `Visitors` and `Visitables` to inherit from,
and Adapters for NonVisitable types.
For this purpose it needs to know the types to be visited and their properties, storing it and forward the properties to its inner templates.

It is the "Facade" to the different templates in the namespaces Cyclic and Acyclic.
Switch between different implementations by choosing `Cyclic::Repository` or `Acyclic::Repository`.

[usage, SPoD](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Defining-which-Types-to-visit)

[implementation](https://github.com/GerdHirsch/Cpp-VisitorFrameworkCyclicAcyclic/wiki/Repository-Implementation)