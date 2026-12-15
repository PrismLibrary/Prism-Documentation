---
sidebar_position: 3
title: Container APIs and adapters
---

# Container APIs and adapters

Use these APIs at application startup, in modules, or at scope boundaries. Prefer constructor injection in views, view models and application services. The shared interfaces let you change containers without changing that code.

## Registration and resolution

| API | When to use it |
| --- | --- |
| `IContainerRegistry` / `IContainerRegistryExtensions` | Register a transient (`Register`), singleton (`RegisterSingleton`), scoped service (`RegisterScoped`) or existing object (`RegisterInstance`). Use `TryRegister*` for optional defaults. |
| `IContainerProvider` / `IContainerProviderExtensions` | Resolve at composition boundaries. The generic helpers mirror the type-based calls. For constructor overrides, pass typed tuples; check the adapter's rules. |
| `IContainerExtension` | Select an adapter at your platform's composition root. Its generic form exposes the native container through `Instance`; native registrations are not portable. |

A named registration uses a string name and is resolved with that same name. Use this for alternate implementations or platform features such as named navigation. Do not assume that native keys, duplicate registrations, or collection ordering behave identically in every adapter; see that package's readme.

```csharp
using Prism.Ioc;

static void RegisterServices(IContainerRegistry registry)
{
    registry.RegisterSingleton<IClock, SystemClock>();
    registry.RegisterScoped<IEditorSession, EditorSession>();
    registry.Register<IExporter, PdfExporter>("pdf");
}

static void Export(IContainerProvider container)
{
    using var scope = container.CreateScope("Export");
    var session = scope.Resolve<IEditorSession>();
    var exporter = scope.Resolve<IExporter>("pdf");
    exporter.Export(session);
}
```

The example's service types are application-defined.

## Scopes

Use `IScopedProvider` to resolve per-scope instances and dispose it when the work ends. `CreateScope(name)`, `GetScope(name)`, and `GetScopeManager()` are optional extensions backed by the scope manager in Prism's built-in adapters. Names are unique under the manager's comparer (case-sensitive by default), and a disposed scope's name can be reused. `IScopeManager` exposes lifecycle events; `IScopeManagerFactory` and `IScopeLifecycle` are for custom container integrations, not required for ordinary applications.

## Host and adapter integration

Use `IServiceCollectionAware` to import an existing `IServiceCollection` and expose an `IServiceProvider` from adapters that implement that contract. The `Populate` and `CreateServiceProvider` helpers throw if the adapter does not implement it. Use `PrismServiceProviderFactory` when the generic host owns the composition process. Check the selected adapter’s package documentation for keyed descriptor and lifetime limitations.

For custom adapters, implement the shared interfaces and validate the behaviors your app depends on, including named registrations, scopes and disposal, constructor overrides, collection ordering and service-collection bridging. A publicly visible generator implementation detail or type in an `Internals` namespace is not an app integration entry point.

## Trimming and Native AOT

Prefer statically visible registrations. `PreserveForContainerAttribute` and `ContainerAot` are shared opt-ins when the generator cannot see an activation type. Preservation retains activation metadata; it does not register a service or change its lifetime. 

| Adapter | What Prism qualifies |
| --- | --- |
| `Prism.Container.Microsoft` | Prism exercises a .NET 11 Windows x64 Native AOT smoke app. Qualify the complete UI app on its own target. |
| `Prism.Container.DryIoc` | Prism exercises trimming on .NET 10 and 11 on Windows x64. Trimming coverage is not Native AOT qualification. |
| `Prism.Container.CastleWindsor` | An option for existing Castle integrations. Not qualified for Native AOT by Prism. |
| `Prism.Container.Grace` | Legacy adapter. The upstream project has been sunset. |
| `Prism.Container.Unity` | Legacy adapter for existing Unity Container apps. |

Start with the adapter supported by your [application platform](../platforms/choose-a-platform.mdx). A container’s supported .NET targets do not imply support on every Prism host.
