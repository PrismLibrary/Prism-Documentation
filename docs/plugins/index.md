---
title: Prism Plugins
sidebar_label: Overview
sidebar_position: 0
---

# Prism Plugins

These guides are public and can be read without signing in. Installing and using the Prism.Plugins packages requires an active **Commercial Plus** subscription and access to the private Prism NuGet feed. The add-ons are separate from the base Prism packages.

Choose the package and version for your executable host. `.Uno.WinUI` means **Uno Platform**, not a standalone WinUI 3 adapter. Support in Prism itself does not imply support for every plugin: check the selected package's targets and the runtime capability you plan to use.

| Plugin family | Start here |
| --- | --- |
| Essentials | [Host setup and portable services](./essentials/index.md) |
| Geolocation | [Register and consume GPS](#geolocation) |
| Background Tasks | [Register a task and choose a scheduling mode](#background-tasks) |
| Logging | [Logging guide](./logging/index.md) and [local-first setup](#logging) |
| MAUI Popups | [Configure a dialog provider](#maui-popups) |
| Observable Regions | [Observe region navigation](#observable-regions) |
| Uno Toolkit | [Build an Uno loading shell](#uno-toolkit) |

## Geolocation

Install the Geolocation adapter for MAUI, WPF, or Uno (the package suffix is `.Maui`, `.Wpf`, or `.Uno.WinUI` on `Prism.Plugin.Essentials.Geolocation`). Set up the host's location permissions and call `registry.RegisterGeolocation()` during registration. Inject `IGpsManager` from `Prism.Plugin.Essentials.Devices.Sensors`. Subscribe to `WhenReading()` for readings, start with `await gps.StartListener(GpsRequest.Foreground)`, and dispose the subscription and `await gps.StopListener()` when the owning operation ends. Geofencing is a separate opt-in via `RegisterGeofencing()`; foreground permission does not imply background authorization or delivery.

## Background Tasks

Select the MAUI, WPF, or Uno adapter for `Prism.Plugin.Essentials.BackgroundTasks`. Configure Essentials and register a serializer before scheduling work. Implement `IBackgroundTask.ExecuteAsync(BackgroundTaskContext, CancellationToken)` and start with foreground execution:

```csharp
registry.RegisterBackgroundTasks(tasks =>
    tasks.Add<SyncTask>("SampleSync", runWhileInForeground: true));
```

`SyncTask` is your application task. Connect the coordinator to the host lifecycle (for example, MAUI's `UsePrismBackgroundTasksLifecycle()`). OS-scheduled work requires platform-specific configuration: Apple hosts need permitted task identifiers and background modes, Android periodic work has a minimum interval, and browser tabs cannot run OS-scheduled jobs. Verify execution on the actual deployment target.

## Logging

Install `Prism.Plugin.Logging.Console` for a local check and configure it from the app's Prism registrations:

```csharp
using Prism.Plugin.Logging;

registry.UsePrismLogging(logging => logging.AddConsole());
```

Inject `Prism.Plugin.Logging.ILogger<T>`. If the app uses `Microsoft.Extensions.Logging.ILogger<T>` instead, use the Microsoft logging interop rather than treating the interfaces as interchangeable. Enable vendor providers deliberately and configure them before sending real data.

## MAUI Popups

Choose **one** provider. In the existing Prism builder callback call `prism.ConfigureMopupDialogs()` for `Prism.Plugin.Popups.Maui`, or `prism.ConfigureCommunityToolkitDialogs()` for `Prism.Plugin.Popups.CommunityToolkit.Maui`. The latter extension is in `Prism.Plugin.Popups`. Register the content and view model with `registry.RegisterDialog<MyDialog, MyDialogViewModel>()`; open it with `IDialogService`, not page navigation. Keep the provider and its dependency versions compatible with your MAUI target.

## Observable Regions

Install `Prism.Plugin.ObservableRegions` and call `registry.AddObservableRegions()` during registration. Once the container is built, use `container.ObserveRegionNavigation(observer => ...)` to subscribe to `observer.Navigation`. Keep and dispose your subscription with the owning component. This observes region navigation, not all page navigation.

## Uno Toolkit

Use `Prism.Plugin.Toolkit.Uno.WinUI` in the Uno app. In the app's shell override, return `this.CreateLoadingShell(defaultRegionName, initialNavigationTarget)` with the region name and registered navigation target for your application. This is Uno-specific startup integration, not a shared Prism application requirement.
