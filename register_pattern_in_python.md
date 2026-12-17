import pypandoc

markdown = r"""# The Register Pattern in Python: Building Extensible Systems Through Dynamic Object Registration

## Introduction

As software systems grow, maintaining flexibility and extensibility becomes increasingly important. A common challenge developers face is how to introduce new functionality without continuously modifying existing code.

Imagine building a data processing application that supports multiple data sources. Initially, the application only needs to process CSV files. Over time, requirements change, and support for JSON, XML, and Excel files becomes necessary.

A straightforward implementation might involve a growing collection of conditional statements:

```python
def get_processor(file_type: str):
    if file_type == "csv":
        return CSVProcessor()

    if file_type == "json":
        return JSONProcessor()

    if file_type == "xml":
        return XMLProcessor()

    raise ValueError(f"Unsupported file type: {file_type}")
```

Although this approach works, it introduces a maintenance problem. Every time a new processor is introduced, the existing factory function must be modified.

As the number of supported implementations increases, the function becomes harder to maintain and increasingly coupled to individual implementations.

The **Register Pattern** offers an alternative.

Instead of explicitly maintaining a central list of implementations, objects can register themselves dynamically with a registry. Other parts of the application can then discover and instantiate these objects without needing to know how they were registered or where their implementations reside.

This article explores how the pattern works, how to implement it in Python, and why it is particularly useful when building extensible software.

## 1. What is the Register Pattern?

The Register Pattern is a design approach in which objects, classes, or components register themselves with a central registry.

The registry acts as a directory of available implementations. Each implementation is associated with a unique identifier, usually a string, which can later be used to retrieve or instantiate it.

For example, a registry might contain:

```text
Registry
    |
    |-- "csv"  -> CSVProcessor
    |
    |-- "json" -> JSONProcessor
    |
    |-- "xml"  -> XMLProcessor
```

When the application needs a particular processor, it looks up the corresponding entry in the registry.

The important distinction is that the application does not need to know about every concrete implementation in advance.

New implementations can be introduced and registered independently.

This makes the Register Pattern particularly useful for plugin architectures, command handlers, serializers, payment providers, database adapters, and ETL processing systems.

## 2. Understanding Dynamic Registration

Dynamic registration means that implementations can add themselves to the registry at runtime rather than requiring developers to manually update a central collection.

Python makes this relatively straightforward because classes are first-class objects. A class can be passed around, stored in a dictionary, and instantiated later.

Consider a simple registry:

```python
class Registry:
    def __init__(self):
        self._registry = {}

    def register(self, name: str, implementation: type):
        self._registry[name] = implementation

    def get(self, name: str):
        return self._registry[name]
```

We can now register different implementations:

```python
class CSVProcessor:
    pass


class JSONProcessor:
    pass


registry = Registry()

registry.register("csv", CSVProcessor)
registry.register("json", JSONProcessor)
```

Retrieving an implementation is straightforward:

```python
processor_class = registry.get("csv")

processor = processor_class()
```

Notice that we registered the class itself rather than an instance of the class.

This is important because it allows the registry to create new instances whenever they are needed.

The registry is effectively storing references to objects that can be instantiated later.

## 3. Automating Registration with Class Decorators

Although the previous example works, it still requires developers to explicitly call `register()` whenever a new implementation is introduced.

We can improve this by using Python decorators.

A decorator allows us to execute registration logic when a class is defined.

First, let's introduce a shared registry:

```python
class Registry:
    _implementations = {}

    @classmethod
    def register(cls, name: str):
        def decorator(implementation: type):
            cls._implementations[name] = implementation
            return implementation

        return decorator

    @classmethod
    def get(cls, name: str):
        return cls._implementations[name]
```

We can now register implementations using a decorator:

```python
@Registry.register("csv")
class CSVProcessor:
    def process(self):
        print("Processing CSV")


@Registry.register("json")
class JSONProcessor:
    def process(self):
        print("Processing JSON")
```

Something interesting happens when Python encounters these decorators.

The class is created, passed to the decorator, and automatically added to the registry.

Conceptually, this:

```python
@Registry.register("csv")
class CSVProcessor:
    pass
```

is equivalent to:

```python
class CSVProcessor:
    pass


CSVProcessor = Registry.register("csv")(CSVProcessor)
```

The decorator registers the class and returns it, allowing the original class definition to remain usable.

We can retrieve implementations without explicitly registering them:

```python
processor_class = Registry.get("csv")

processor = processor_class()
processor.process()
```

Output:

```text
Processing CSV
```

This is dynamic registration through class decorators.

## 4. Taking It Further: Automatic Registration Through Inheritance

Another interesting approach is to use Python's `__init_subclass__` method.

This special method is called automatically whenever a class inherits from a particular base class.

We can use it to register subclasses as soon as they are defined.

```python
class Processor:
    registry = {}

    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)

        name = getattr(cls, "name", None)

        if name:
            Processor.registry[name] = cls

    def process(self):
        raise NotImplementedError
```

Now, let's define some implementations:

```python
class CSVProcessor(Processor):
    name = "csv"

    def process(self):
        print("Processing CSV")


class JSONProcessor(Processor):
    name = "json"

    def process(self):
        print("Processing JSON")
```

Without explicitly calling a registration method, both subclasses are automatically added to the registry.

We can inspect the registry:

```python
print(Processor.registry)
```

Conceptually, the result is:

```text
{
    "csv": CSVProcessor,
    "json": JSONProcessor
}
```

We can now instantiate implementations dynamically:

```python
processor_type = "json"

processor_class = Processor.registry[processor_type]
processor = processor_class()

processor.process()
```

Output:

```text
Processing JSON
```

This approach is particularly useful when building frameworks where developers are expected to extend functionality by creating new subclasses.

The framework handles registration automatically.

## 5. Practical Example: Building a Plugin System

Let's consider a more realistic scenario.

Suppose we are building an ETL application that supports multiple data loaders.

Instead of writing conditional statements to determine which loader to use, we can create a registry of available loaders.

First, define a common interface:

```python
from abc import ABC, abstractmethod


class Loader(ABC):

    @abstractmethod
    def load(self, records: list[dict]) -> None:
        pass
```

Next, create a registry:

```python
class LoaderRegistry:
    _loaders = {}

    @classmethod
    def register(cls, name: str):
        def decorator(loader: type[Loader]):
            cls._loaders[name] = loader
            return loader

        return decorator

    @classmethod
    def create(cls, name: str) -> Loader:
        try:
            loader_class = cls._loaders[name]
        except KeyError:
            raise ValueError(
                f"Unknown loader: {name}"
            ) from None

        return loader_class()
```

Now, implementations can register themselves:

```python
@LoaderRegistry.register("database")
class DatabaseLoader(Loader):

    def load(self, records: list[dict]) -> None:
        print(f"Loading {len(records)} records into database")


@LoaderRegistry.register("api")
class APILoader(Loader):

    def load(self, records: list[dict]) -> None:
        print(f"Sending {len(records)} records to API")
```

The application can select a loader at runtime:

```python
def execute_load(
    destination: str,
    records: list[dict]
) -> None:
    loader = LoaderRegistry.create(destination)
    loader.load(records)


records = [
    {"id": 1, "name": "Keyboard"},
    {"id": 2, "name": "Digital Piano"},
]

execute_load("database", records)
execute_load("api", records)
```

Output:

```text
Loading 2 records into database
Sending 2 records to API
```

Notice that `execute_load()` has no knowledge of `DatabaseLoader` or `APILoader`.

It simply asks the registry for an implementation.

If a new loader is introduced, such as an Azure Blob Storage loader, we only need to implement the class and register it.

The existing execution logic does not need to change.

This is a practical demonstration of the Open/Closed Principle: software entities should be open for extension but closed for modification.

## 6. Why Use the Register Pattern?

There are several advantages to using this approach.

**1. Extensibility**

New implementations can be introduced without modifying existing application logic.

**2. Reduced coupling**

The application depends on abstractions and registry lookups rather than concrete implementations.

**3. Dynamic discovery**

Implementations can register themselves when their modules are imported, making it easier to build plugin-based architectures.

**4. Centralised management**

The registry provides a single place to discover available implementations.

**5. Cleaner application logic**

Instead of maintaining long conditional statements or large factory functions, application code can delegate implementation selection to the registry.

## 7. Things to Consider

Although the Register Pattern is useful, it is not without trade-offs.

**Import-time registration**

Decorators and `__init_subclass__` execute when Python imports or defines classes. If a module containing an implementation is never imported, its registration code will never run.

This is particularly important when building plugin systems. You need a mechanism to ensure that plugin modules are discovered and imported.

**Duplicate registrations**

Two implementations might accidentally register themselves using the same identifier.

A production registry should decide whether duplicate registrations are allowed or should raise an exception.

**Global state**

A registry implemented using a class-level dictionary introduces shared mutable state. This can make tests harder to isolate and can create problems when multiple application instances need separate registries.

For larger applications, an instance-based registry with explicit dependency injection may be preferable.

**Type safety**

A registry should validate that registered implementations satisfy the expected interface or protocol.

Otherwise, an invalid implementation might be registered successfully and only fail much later when the application attempts to use it.

## Conclusion

The Register Pattern provides a simple but powerful way to build extensible software.

By allowing classes or objects to register themselves dynamically, applications can discover and instantiate implementations without maintaining explicit references to every concrete class.

Python provides several mechanisms for implementing this pattern, including decorators, `__init_subclass__`, and ordinary registration methods.

The choice depends on the complexity of the application and how much control is required over registration.

For smaller applications, a simple dictionary-based registry might be sufficient. For larger systems, an instance-based registry with explicit interfaces, validation, and dependency injection can provide better control.

Ultimately, the real value of the Register Pattern is not simply reducing the number of lines of code. It is creating a system where new functionality can be introduced with minimal disruption to existing components.

That is what makes it a useful technique when designing maintainable, modular, and extensible software.

---

## A Note on Terminology

The Register Pattern is best understood as an architectural technique rather than a formally standardised Gang of Four (GoF) design pattern like Factory Method, Observer, or Strategy.

It is also useful to distinguish between two related concepts:

- **Dynamic registration:** An implementation adds itself to a registry.
- **Dynamic discovery:** The application finds available implementations, potentially by scanning modules, loading entry points, or discovering plugins.

You can register classes automatically with decorators, but that does not automatically mean Python will discover every plugin in your project.
"""

output_path = "/mnt/data/register-pattern-python.md"
pypandoc.convert_text(
    markdown,
    "md",
    format="md",
    outputfile=output_path,
    extra_args=["--standalone"],
)
print(f"Created: {output_path}")
