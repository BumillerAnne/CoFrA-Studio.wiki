The CoFrA metamodel is based on the de-facto standard MDE framework _Eclipse Modelling Framework (EMF)_.
For the structural part, we use the _Ecore_ language, which provides structural modeling capabilities similar to the UML class diagram. We have chosen the EMF as this is the leading metamodelling framework, offering several metamodelling technologies such as Ecore to encode the structure of metamodels, and _Object Constraint Language (OCL)_ to encode the static semantics of metamodels (to restrict the scope of some concepts). 
We benefit from the EMF ecosystem to provide an integrated no-code environment on top of our modeling framework.

We provide the following files [here](https://github.com/BumillerAnne/CoFrA-Studio/tree/main/CoFrA%20Metamodel%20Implementation):
* .ecore file
* .aird file
* .genmodel file
* .ocl file