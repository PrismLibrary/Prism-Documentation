---
sidebar_position: 1
---

# Navigation

Choose a navigation model based on what changes in your UI, not just which framework hosts it.

- **[Region navigation](regions/index.md)** replaces or activates views inside named areas of an existing shell. WPF, Uno Platform, Avalonia, and .NET MAUI provide region navigation. The pending native WinUI integration also supports regions.
- **Page navigation** is specific to .NET MAUI. It navigates between pages and follows the MAUI navigation stack. In an application that uses both models, use page navigation to reach a page and regions to change content within it.

Both approaches use `INavigationParameters`, but region and page navigation use different services and target registration conventions. You can share route names and parameter contracts without assuming that one service or URI works unchanged on every host. See [Choose a platform](../platforms/choose-a-platform.mdx) for host-specific startup.
