# Understanding Modules
Modules are the core of Gourd's concept and contain commands, and an inhibitor. The inhibitor is used to inhibit command usage, and is applied to the entire module.

## Creating a Module
Modules can be created in two ways:

Using `NewModule()`:
```go
// Using NewModule() is the preferred way of creating a module
// It automatically creates a module with a NilInhibitor 
// This can be overwritten later, if desired
GeneralModule := gourd.NewModule("General")
```

Explicitly Creating a Module:
```go
GeneralModule := &gourd.Module{
    // Sets the module's name to "General"
    Name:      "General", 
    // NilInhibitor is an inhibitor that does not restrict usage.
    // Any command can be invoked by anyone.
    Inhibitor: gourd.NilInhibitor{},
}
```

## Creating an Inhibitor

## Adding Commands