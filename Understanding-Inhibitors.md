# What the heck is an inhibitor??
Inhibitors are one of the most unique features of Gourd. Instead of simply assigning a role or a permission to each command and calling it a day, Gourd has a fully-involved Inhibitor system that can account for every type of restriction. (If I missed one, feel free to make an issue or reach out to me on Discord).

Most inhibitors require a Value and Response to work correctly.
* The Value field is used in inhibitors that need an additional value, such as role IDs, or permissions required.
* The Response field is optional. If it is set, the given interface will be sent when the command gets inhibited, or when the user who invoked the command does not have the required access. It is compatible with any interface that Disgord's SendMsg() uses. (strings, embeds, files, etc)  

Currently there are 5 module inhibitors:
* Nil Inhibitor
* Role Inhibitor
* Permission Inhibitor
* Keyword Inhibitor
* Owner Inhibitor


## Nil Inhibitor
The NilInhibitor is the most straightforward of all inhibitors. If a Nil Inhibitor is added to a module, the module will not require any special permissions or roles to access. Furthermore, all modules initialized through `gourd.NewModule()` are automatically given a Nil Inhibitor, and can be overwritten later if desired.

### Adding a Nil Inhibitor to a module:
```go
TestModule := gourd.NewModule("Test")
inhibitor := gourd.NilInhibitor{}
TestModule.SetInhibitor(inhibitor)

// Alternate method, without using NewModule()
TestModule := &gourd.Module{
    Name: "Test",
    Inhibitor: gourd.NilInhibitor{},
}
```

The Nil Inhibitor has no fields, and no response.

## Role Inhibitor

## Permission Inhibitor

## Keyword Inhibitor

## Owner Inhibitor