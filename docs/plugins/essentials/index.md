---
sidebar_position: 1
title: Essentials
sidebar_label: Getting Started
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Essentials

## Choose and register your adapter

Prism Essentials separates shared service contracts from platform implementations. Keep your view models and services on `Prism.Plugin.Essentials`, then install and register a framework adapter in the executable app. Shared code can use constructor injection without taking a dependency on MAUI, WPF, or Uno types.

The API is generally inspired by a combination of Xamarin/.NET MAUI Essentials and in the case of the [Stores](io/stores.md) is inspired by one of our favorite libraries [Shiny.NET](https://shinylib.net).

<Tabs groupId="platform">
<TabItem value="maui" label=".NET MAUI">

Be sure to install `Prism.Plugin.Essentials.Maui`

```cs
builder.UseMauiApp<App>()
    .UsePrism(prism => prism.UsePrismEssentials());
```

</TabItem>
<TabItem value="wpf" label="WPF">

Be sure to install `Prism.Plugin.Essentials.Wpf`

```cs
protected override void RegisterTypes(IContainerRegistry containerRegistry)
{
    containerRegistry.UsePrismEssentials();
}
```

</TabItem>
<TabItem value="uno-platform" label="Uno Platform">

Be sure to install `Prism.Plugin.Essentials.Uno.WinUI`

```cs
protected override void ConfigureApp(IApplicationBuilder builder)
{
    builder.ConfigurePrismEssentials();
}

protected override void RegisterTypes(IContainerRegistry containerRegistry)
{
    containerRegistry.UsePrismEssentials();
}
```

</TabItem>
</Tabs>

The Prism 10 Essentials projects target .NET 10 and .NET 11. WPF uses Windows-specific assets; .NET MAUI and Uno select assets for the actual runtime. The `Uno.WinUI` package is for **Uno Platform**, not a standalone WinUI 3 adapter. There is no dedicated Avalonia or standalone WinUI Essentials adapter in this release source. For those hosts, reference the portable contracts and supply your own implementations for the services you use. Framework support in Prism itself does not imply Essentials support.

## Consume an Essentials service from shared code

```csharp
using Prism.Plugin.Essentials.Networking;

public sealed class NetworkStatus(IConnectivity connectivity)
{
    public NetworkAccess Current => connectivity.NetworkAccess;
}
```

`IConnectivity.State()` supplies the current connection state on subscription, then reports network access or profile changes. Dispose the subscription when the consumer is no longer active. Notifications can arrive on a background thread; dispatch UI updates through the host.

## Check the capability, not just the framework

A registered service can have an unsupported implementation on a particular runtime. For example, `IDeviceDisplay` is backed by native implementations on Android and iOS in MAUI and Uno, while WPF, Uno desktop/browser/WinUI, and MAUI Windows/Mac Catalyst report that this feature is unsupported. Read `MainDisplayInfo` on the host UI thread, remove change listeners when the view closes, and release any `KeepScreenOn` request. A display snapshot is not a window or viewport measurement.

Native permissions and runtime policies still apply. Validate the capabilities you use on each deployed target. For stores used in trimmed or Native AOT applications, use source-generated JSON metadata for persisted models and verify the published app. This guidance does not qualify every Essentials API or host for Native AOT.

:::note
Prism.Plugins including Prism.Plugin.Essentials is only available for those with an active Commercial Plus license, and is available on the private Prism NuGet server.
:::
