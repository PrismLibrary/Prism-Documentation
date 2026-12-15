---
sidebar_position: 1
uid: Magician.Index
---

# Prism Magician

Prism Magician reduces routine Prism code with compile-time source generators, build diagnostics, and IDE code fixes. It does not use IL weaving or require runtime initialization.

:::important Commercial Plus
Prism Magician is a Commercial Plus subscriber product, not part of the Community package set. Install it from your authorized Prism feed. You can read this documentation without signing in. The optional runnable samples live in the [subscriber repository](https://github.com/PrismLibrary/Prism.Magician).
:::

## Get started

1. Start with a working Prism app and keep its platform and container packages.
2. Add a reference to `Prism.Magician` from your authorized feed. Use a compiler that supports C# 14 partial properties and field-backed accessors.
3. Try one generated property before changing how your application registers types:

```csharp
using Prism.Magician;
using Prism.Mvvm;

public partial class EditorViewModel : BindableBase
{
    [Bindable]
    public partial string? Title { get; set; }
}
```

Both the class and property are partial. The generated accessor uses Prism's property-change behavior. There is no Magician initializer to call.

## Add generated registration when you need it

| Application | Startup pattern |
| --- | --- |
| .NET MAUI | Use `UsePrismMagician` when building the app. |
| WPF, Uno Platform, Avalonia | Make the Prism application class partial and use the generated registration override, or keep a handwritten callback and call an explicit generated hook. |
| Prism modules | Call the generated registration method from the module's own `RegisterTypes` callback so services are registered when Prism activates that module. |

### MAUI startup

```csharp
MauiApp.CreateBuilder()
    .UseMauiApp<App>()
    .UsePrismMagician(prism => prism.CreateWindow("EditorPage?id=42"))
    .Build();
```

The route must match a registered page in your application. Magician registers the current assembly's attributed services and views before the navigation callback. With multiple container adapters, choose one explicitly with `UsePrismMagician<TContainer>(configure)` or pass an adapter instance to `UsePrismMagician`.

### Keep an existing registration callback

```csharp
public partial class RegistrationSetup
{
    [Prism.Magician.GenerateRegistrations]
    public partial void RegisterGenerated(Prism.Ioc.IContainerRegistry registry);
}
```

Call the generated method from your existing Prism registration callback. In an assembly with several application or module owners, put the hook in its owner and use `[RegistrationOwner]` to assign services or views to that owner. Don't use automatic and explicit registration together for the same owner. In a module using automatic generation, call its generated `Abracadabra(containerRegistry)` from `IModule.RegisterTypes`.

### Navigation and dialogs

Put `[AutoInitialize]` on a partial view model to generate `InitializeParameters`, then call it from the navigation lifecycle callback appropriate to your platform. Mark required keys with `[AutoInitializeParameter("key", true)]`. For dialogs, `[DialogAware]` can generate missing `IDialogAware` members. When combined with `[AutoInitialize]`, its generated dialog-open callback initializes the parameters; hand-written callbacks remain yours to wire.

If the build reports `PMAG015`, check that the owner is partial and that your hook doesn't conflict with a manual override. `PMAG016` points to invalid or ambiguous container selection. `PMAG017` identifies a module that doesn't call its generated registration method.

Prism's platform list and Magician's verification coverage are different. Magician samples cover WPF, .NET MAUI, Uno Platform and Avalonia on .NET 10 and 11. Uno's Windows head is not standalone native Prism WinUI. Source generation alone also does not qualify an app for Native AOT; validate your platform, container, and application dependencies separately.
