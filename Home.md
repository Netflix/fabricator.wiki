Fabricator is a library that combines dynamic component management with configuration driven dependency injection.  It is useful when creating a library of components (ex. DB Client, Messaging Client, HTTP client, etc..) that can have different implementations and the components are specified and wired using a configuration file.  More importantly these components may be added at runtime.  Most dependency injection frameworks focus more on static configurations that are defined when an application bootstrap and do not deal well with dynamically creating components at runtime.  Fabricator allows for dynamic component creation using the static bindings of dependency injection to define the component types and their implementations.

Fabricator is geared towards a coding style that uses the Builder pattern.  In using the builder pattern it is easier to use code directly (not just through configuration), especially in unit tests.

Note the all the examples here assume Guice is used as the DI library.  At the time of this writing Guice is the only DI supported by Fabricator but others may be added with little effort. 

## Overview
Before going into more details let's take a look at how objects managed by Fabricator are injected into an application.  Let's assume that we have an abstraction for DbClient with several implementations such as FooDbClient.  Once all the DI bindings are set up an instance of DbClient can be referenced as follows,

```java
public class SomeService {
     @Inject
     public SomeService(ComponentManager<DbClient> dbClientManager) {
          DbClient dbClient = dbClientManager.get("mydb");
     }
}
```

Under the hood, Fabricator will have bindings for ComponentManager<DbClient> and a core configuration (details on that later).  From the configuration Fabricator will determine which type of DbClient to instantiate.  For example, this may be specified in a configuration file as mydb.db_client.type=foo.  Fabricator will first instantiate the builder class that is part of the FooDbClient class and then bind the configuration using standard naming conventions such as someProperty -> withSomeProperty.  Once complete Fabricator will call the build() method of the Builder to create the actual instance of FooDbClient.

## Builder Pattern

Fabricator builds on code that uses the Builder pattern.   

The builder pattern offers several useful features,
1.  'Fluent' style object construction
2.  Default values
3.  No confusing constructors with lots of arguments.
4.  Real objects can have final fields

Example of how an object is constructed with a builder,
```java
DbClient client = FooDbClient.builder()
    .withTimeout(1000)
    .withBaseUrl("protocol://somedb")
    .build();
```

Example of how to write a class using the Builder pattern

```java
@TypeImplementation("foo")
public class FooDbClient implements DbClient {
     public static final long DEFAULT_READ_TIMEOUT = 1000;

     public static class Builder {
         private long readTimeout = DEFAULT_READ_TIMEOUT;

         public Builder withReadTimeout(long readTimeout) {
             this.readTimeout = readTimeout;
             return this;
         }

         public FooDbClient build() {
             Preconditions
         }
     }

     public static Builder builder() {
          return FooDbClient(this);
     }
     
     final long readTimeout; 

     private FooDbClient(Builder builder) {
         this.readTimeout = builder.readTimeout;
     }
     
}
```

```java
@Type("db_client")
public interface DbClient {
    public Object read(String id);
    public void write(Object obj);
}
```

## Polymorphic types
Fabricator simplifies configuration of polymorphic types by introducing two annotations, @Type and @TypeImplementation. These correspond to the property naming convention, ${id}.${type}.type=${type_implementation} and help Fabricator determine which type of objects to create.  Note that the annotations provide syntactic sugar and the same information can be supplied by more verbose bindings in a Guice module.
 
 ```java
@Type("db_client")
public interface DbClient {
    ...
}
```
```java
@TypeImplementation("foo")
public class FooDbClient implements DbClient {
    ...
}
```

## Configuration binding
Fabricator at its core provides very robust configuration binding.  Each application is expected to have a single core configuration source from which all component configurations are extracted during the binding process.  Fabricator currently supports property based (including Archaius) core configuration as well as JSON based runtime configuration (more details about this later).  Any number of other core configuration types, such as JSON or YAML, may be implemented with little effort.  By default fabricator will bind to properties using the following naming convention,
${component_id}.${component_type}.  For example, a DbClient named 'mydb' will have properties,

```java
mydb.db_client.type=foo
mydb.db_client.readTimeout=1000
```

Note that the first line indicates that 'mydb' id is a type of 'db_client' implemented by the 'foo' implementation of 'db_client'.  

Note that once the type 'foo' has been determined all other properties will map directly to any properties of the FooDbClient.Builder class.  This helps to greatly simplify configuration code in that relevant configuration options reside with the implementation rather than a single large configuration interface with confusing and conflicting configuration options that apply to different implementations. 

The core configuration source to use is specified by installing a Guice module.

To use Archaius,

```java
Guice.createInjector(
     ...
     new ArchaiusConfigurationModule()
)
```

To use a simple properties object,

```java
Guice.createInjector(
     ...
     new PropertiesConfigurationModule(thePropertiesObject) 
)
```

## Component Manager
The component manager holds all instances created by fabricator and provides lifecycle management for these objects.  When using DI the component manager is injectable and can be used as follows,

```java
public class SomeService {
     @Inject
     public SomeService(ComponentManager<DbClient> dbClientManager) {
          DbClient dbClient = dbClientManager.get("mydb");
     }
}
```

Alternatively, if a named binding was provided in a Guice module a component may be injected directly as follows,

```java
public class SomeService {
     @Inject
     public SomeService(@Named("mydb") DbClient dbClient) {
     }
}
```

To enable a component type to be managed by fabricator one must install a Guice module as follows,

```java
Guice.createInjector(
    new ComponentModuleBuilder<DbClient>() 
        .manager(SynchronizedComponentManager.class)
        .implementation(FooDbClient.class) // There will be one of these for each implementation
        .build(DbClient.class);
```

## Dependency injection
Fabricator uses DI in two ways.  The first, delegates construction of instances to DI (but falls back to newInstance() when not using DI).  The DI framework is expected to inject all existing bindings as well as any JIT bindings for which a default implementation exists.  For many DI frameworks this may only work for methods annotated with @Inject.

The second use is to link any configuration with static DI bindings or dynamic resources managed by other component managers.  This is a very powerful feature as it allows policy driven components or components with named dependencies on other types of components to be customized via configuration or using DI bindings without having to modify any library code.

To illustrate this lets look at the example of a configurable backoff policy.

Our DbClient would look like this, 

```java
class FooDbClient implements DbClient {
    public static class Builder {
       Builder withBackoff(Backoff backoff);
       ...
    }
    ...
} 
```

Example of Backoff interface,

```java
@Type("backoff")
public interface Backoff {
    long getNextDelay(long attemptCount);
}
```

Concrete backoff types are expected to be implemented using the builder pattern as well.

```java
@TypeImplementation("fixed")
public class Fixedbackoff implements Backoff {
    public static class Builder {
        Builder withDelay(long delay) {
            ...
        }
        ...
    }
}
```

```java
@TypeImplementation("exp")
public class ExpBackoff implements Backoff {
    public static class Builder {
        Builder withDelay(long delay) {
            ...
        }
        Builder withMaxDelay(long maxDelay) {
            ...
        }
        ...
    }
} 
```

A backoff object may be injected using one of several mechanisms,

### Embedded object 
The first case illustrates how a new object may be constructed in place with DI. 

```java
mydb.db_client.backoff.type=exp
mydb.db_client.backoff.delay=1000
mydb.db_client.backoff.maxDelay=10000
```

This would be equivalent to writing the code
```java
DbClient client = FooDbClient.builder()
    .withBackoff(ExpBackoff.builder() 
        .withDelay(1000)
        .withMaxDelay(10000)
        .build())
    .build();
```

### Singleton binding
This is not very useful for this particular example since it would mean there is only 1 backoff policy,

```java
bind(Backoff.class).to(ExpBackoff.class);
```

### Named static bindings

```java
mydb.db_client.backoff.default
```

```java
bind(Backoff.class).annotatedWith(Names.named("default")).toInstance(ExpBackoff.builder() 
        .withDelay(1000)
        .withMaxDelay(10000)
        .build())
```

### MapBinder
MapBinder is very similar to named bindings,

```
mydb.db_client.backoff.default
```

```java
MapBinder<String, Backoff> bindings = MapBinder.newMapBinder(binder(), String.class, Backoff.class);
bindings.addBinding("default").toInstance(ExpBackoff.builder() 
        .withDelay(1000)
        .withMaxDelay(10000)
        .build())
```

## Dynamic property binding

Fabricator can inject dynamically changing properties simplify by having the withProperty method accept a Supplier or ListenableSupplier.

## Future features
### Multiple configuration bindings
The idea here is to easily allow for an object to be configured using multiple passes of bindings from different configuration sources.  For example, have default configuration applied from prefix 'default.db_client.' and then the read configuration from 'mydb.db_client
### Configuration interception
Intercept an object after its configuration is bound but before its build() method is called so that extract checks can be performed. 
### Documentation
Generate full configuration documentation with all supported full property names and default values for each implementation type separately 
### Runtime component management via a UI or REST API
