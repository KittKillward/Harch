# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Harch is a .NET MAUI Blazor Hybrid app: a native MAUI shell hosting a Blazor UI in a `BlazorWebView`. It targets .NET 11 with a single project, `Harch/Harch.csproj`. The code is currently the stock project template (Home, Counter and Weather sample pages), with no services, data layer or backend yet.

The planned product is a calorie tracker. Read `docs/product.md` before planning or building features: it defines the terms, scenarios and first-version scope. The build order is in `docs/milestones.md`. Don't settle its open questions by assumption; ask, then record the answer under "Decisions" there.

## Commands

The project is multi-targeted, so pass `-f` to build one platform. Without it, every target framework available on the host OS is built.

```
dotnet build Harch/Harch.csproj -f net11.0-windows10.0.19041.0
dotnet run --project Harch/Harch.csproj -f net11.0-windows10.0.19041.0
dotnet build Harch/Harch.csproj -f net11.0-android
```

The other targets are `net11.0-ios` and `net11.0-maccatalyst`. The Windows target is only included when building on Windows.

**Android builds need an ASCII-only path.** They fail with `APT2265` if the checkout path contains non-ASCII characters (e.g. Cyrillic folder names), and so does a build without `-f`. The code is not at fault: the same commit builds from an ASCII path. The Windows target is unaffected.

To build Android without moving the repo, create a directory junction at an ASCII path and build through it:

```
New-Item -ItemType Junction -Path C:\NonCyrilicDev\Junctions\Harch -Target <repo path>
dotnet build C:\NonCyrilicDev\Junctions\Harch\Harch\Harch.csproj -f net11.0-android
```

There is no test project and no linter or `.editorconfig`.

## Architecture

Startup passes through both UI stacks:

1. `Platforms/<OS>/` entry points all call `MauiProgram.CreateMauiApp()`, the single place for DI registration and app configuration.
2. `App.xaml.cs` creates the window with `MainPage`, whose only content is the `BlazorWebView`.
3. The web view loads `wwwroot/index.html` and mounts `Components/Routes.razor` at `#app`. From there on it is ordinary Blazor routing, with `Layout/MainLayout.razor` as the default layout.

UI work therefore belongs in `Components/`, not in XAML. Components run in the native .NET process, not in WebAssembly or on a server, so they can inject services and call MAUI/platform APIs directly.

Details that are easy to trip over:

- **XAML namespaces:** the XAML files under `Harch/` omit the default and `x:` `xmlns` declarations because MAUI supplies them implicitly. This is intentional; `Platforms/Windows/App.xaml` is WinUI XAML and follows WinUI rules instead.
- **CSS:** `EnableDefaultCssItems` is off so that Blazor handles CSS instead of MAUI. Component styles go in `*.razor.css` (bundled into `Harch.styles.css`), global styles in `wwwroot/app.css`.
- **Bootstrap:** only the Bootstrap CSS is vendored, not its JavaScript, so components that rely on Bootstrap JS (modals, dropdowns) won't work as is.
- **Nav icons:** there is no icon font. Each `bi-*-nav-menu` class is an inline SVG defined in `NavMenu.razor.css`, so a new nav item needs its own class there.
- **Assets:** files in `Resources/Raw` are read with `FileSystem.OpenAppPackageFileAsync`; files the web view loads by URL go in `wwwroot`.
- **Windows packaging:** the app is unpackaged (`WindowsPackageType` is `None`), so APIs that require package identity are unavailable.
