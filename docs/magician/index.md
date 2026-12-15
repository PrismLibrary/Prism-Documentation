---
sidebar_position: 1
uid: Magician.Index
---

# Prism Magician

Prism Magician reduces routine Prism code with compile-time source generators, build diagnostics, and IDE code fixes. It does not use IL weaving or require runtime initialization.

:::important Commercial Plus
Prism Magician is a Commercial Plus subscriber product, not part of the Community package set. Install it from your authorized Prism feed. The [subscriber repository](https://github.com/PrismLibrary/Prism.Magician) contains the detailed guide and runnable samples and requires access.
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

Do not use automatic and explicit registration for the same owner. See the [subscriber guide](https://github.com/PrismLibrary/Prism.Magician/blob/master/ReadMe.md) for container selection, navigation-parameter initialization, dialog lifecycle, and diagnostics.

Prism's platform list and Magician's verification coverage are different. Magician samples cover WPF, .NET MAUI, Uno Platform and Avalonia on .NET 10 and 11. Uno's Windows head is not standalone native Prism WinUI. Source generation alone also does not qualify an app for Native AOT; validate your platform, container, and application dependencies separately.
