# Harch

A calorie tracking app. Save foods and recipes once, then log meals by picking an item and entering grams. For dishes with unknown calories, attach a photo; at the end of the day the app prepares a prompt and a photo collage to send to an AI chat for an estimate.

**Status:** planning. The features above are not implemented yet, and the code is still the project template.

See [docs/product.md](docs/product.md) for the full description and [docs/milestones.md](docs/milestones.md) for the plan.

Android is the main platform; a Windows version for viewing synced data is planned.

## Tech

.NET 11, .NET MAUI Blazor Hybrid.

## Build

Requires the .NET 11 SDK with the MAUI workloads.

```
dotnet build Harch/Harch.csproj -f net11.0-windows10.0.19041.0
dotnet build Harch/Harch.csproj -f net11.0-android
```

On Windows, the Android build fails if the repository path contains non-ASCII characters. See [CLAUDE.md](CLAUDE.md) for a workaround.

## License

See [LICENSE.txt](LICENSE.txt).
