Fabricator is a library that combines dynamic component management with configuration driven DI.  It is useful when creating a library of components that can have varying implementations.  In addition, Fabricator is geared towards a coding style that uses the Builder pattern.  In using the builder pattern it is easier to use code directly, especially in unit tests, but also provides an established convention to inject dependencies and configurations. 

## Builder Pattern


## Dependency injection
Fabricator defers construction of instances to DI or newInstance() when not using DI.  The DI framework is expected to inject all existing bindings as well as any JIT bindings for which a default implementation exists.  For many frameworks this may only work for methods annotated with @Inject.

## Configuration binding

## Dynamic configuration binding