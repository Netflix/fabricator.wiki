Fabricator is a library that combines dynamic component management with configuration driven DI.  It is useful when creating a library of components that can have varying implementations.  In addition, Fabricator is geared towards a coding style that uses the Builder pattern.  In using the builder pattern it is easier to use code directly (not just through configuration), especially in unit tests, but also provides an established convention to inject dependencies and configurations. 

Note the all the examples here assume Guice is used as the DI library.  At the time of this writing Guice is the only DI supported by Fabricator but others may be added with little effort. 

## Builder Pattern

Fabricator builds (pun intended) on code that uses the Builder pattern.  The builder pattern offers several useful features,
1.  'Fluent' style object construction
2.  Default values
3.  No confusing constructors with lots of arguments.
4.  Real objects can have final fields

Example of how an object is constructed with DI,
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

## Configuration binding
Fabricator at its core provides very robust configuration binding.  Each application is expected to have a single core configuration source from which all component configurations are extracted during the binding process.  Fabricator currently supports property based (including Archaius) core configuration as well as JSON based runtime configuration (more details about this later).  Any number of other core configuration types, such as JSON or YAML, may be implemented with little effort.  By default fabricator will bind to properties using the following naming convention,
${component_id}.${component_type}.  For example, a DbClient named 'mydb' will have properties,

```java
mydb.db_client.type=foo
mydb.db_client.readTimeout=1000
```

Note that once the type 'foo' has been determined all other properties will map directly to any properties of the FooDbClient.Builder class.  This makes it possible to avoid having a single huge configuration class with confusing and conflicting configuration options because they apply to different implementations. 

The configuration source to use is specified by installing a Guice module,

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
The component manager holds all instances created via fabricator and provides lifecycle management for these objects.  When using DI the component manager is injectable and can be used as follows,

```java
public class SomeService {
     @Inject
     public SomeService(ComponentManager<DbClient> dbClientManager) {
          DbClient dbClient = dbClientManager.get("mydb");
     }
}
```

Alternatively, if a named binding was provided in a Guice module a component may be injected as follows,

```java
public class SomeService {
     @Inject
     public SomeService(@Named("mydb") DbClient dbClient) {
     }
}
```

To enable a component type to be managed by fabricator install the following Guice module

```java
Guice.createInjector(
    new ComponentModuleBuilder<DbClient>() 
        .manager(SynchronizedComponentManager.class)
        .implementation(FooDbClient.class) // There will be one of these for each implementation
        .build(DbClient.class);
```

## Dependency injection
Fabricator uses DI in two ways.  The first, delegates construction of instances to DI but falls back to newInstance() when not using DI.  The DI framework is expected to inject all existing bindings as well as any JIT bindings for which a default implementation exists.  For many frameworks this may only work for methods annotated with @Inject.

The second use is to link any configuration with static bindings or dynamic resources managed by other component managers.  This is a very powerful feature as it allows policy driven components or components with named dependencies on other types of components to be customized via configuration or using DI bindings without having to modify any library code.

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

Concrete backoff types are expected to be implemented as the builder pattern as well.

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
The first case illustrates how a new object may be constructed in place.  There is no DI here.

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
This is not very useful here since it would mean there is only 1 backoff policy,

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
 TBD

## Future features
### Multiple configuration bindings
The idea here is to easily allow for an object to be configured using multiple passes of bindings from different configuration sources.  For example, have default configuration applied from prefix 'default.db_client.' and then the read configuration from 'mydb.db_client
### Configuration interception
Intercept an object after its configuration is bound but before its build() method is called so that extract checks can be performed. 
### Documentation
Generate full configuration documentation with all supported full property names and default values for each implementation type separately 
### Runtime component management via a UI or REST API
