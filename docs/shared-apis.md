---
sidebar_position: 2
title: Shared Prism APIs
---

# Shared Prism APIs

Start with the Prism contracts shared by your platforms. Keep view models independent of controls and native framework types; put application startup, view registration, and dispatcher integration in the platform host.

| Area | Use in shared code | Host-specific boundary |
| --- | --- | --- |
| View models | Derive from `BindableBase` and use `SetProperty` to notify bound consumers when a value changes. Prefer explicit dependencies passed through constructors. | Bind and display the view model using your platform’s XAML and view-model wiring. |
| Commands | Use `DelegateCommand` for synchronous actions and `AsyncDelegateCommand` for asynchronous work. An async command does not allow parallel execution by default. Pass any cancellation token through to the asynchronous operation if it supports cancellation. | The binding, UI dispatcher and visual feedback belong in the host. |
| Modules | Use `IModule.RegisterTypes` to register module dependencies, then `OnInitialized` for initialization which needs those registrations. | Module discovery and loading depend on how the host configures its catalog. |
| Dialogs | Implement `IDialogAware` in the dialog view model. Use `RequestClose` to report a result; use shared registration keys rather than referring to view types from view models. | Register the view and provide its presentation in the host. |
| Navigation and lifetime | Choose the contract that matches the navigation surface. Region membership and view activation are distinct. Use the lifecycle interface supported by that surface for cleanup rather than assuming every view unload destroys its view model. | Page navigation, region adapters and teardown timing vary by host. |

See [Choose a platform](platforms/choose-a-platform.mdx), [Dialogs](dialogs/index.md), [Navigation](navigation/index.md), [Modularity](modularity/index.md), and [Container APIs and adapters](dependency-injection/container-apis.md).
