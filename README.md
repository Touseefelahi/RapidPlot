# RapidPlot

Fast plotting for .NET, built for engineering and real-time data. GPU rendered, made for Avalonia.

**Docs:** https://touseefelahi.github.io/RapidPlot

![RapidPlot showing one million points](images/signal-1m.png)

- **Millions of points, smooth.** A frame costs about the same for 1M or 100M samples (0.7 ms CPU for 100M).
- **GPU rendering** with OpenGL, and a software fallback when no GPU is available.
- **Live data** from any thread at millions of samples per second.
- **3D plots:** lit surfaces with colormaps, million point clouds, thick 3D lines, orbit camera.
- **Simple API:** `plot.Add.Signal(data)`.
- **Follows your app's theme**, font and text color. Works with any Avalonia theme (Fluent, Actipro and others).
- **MVVM friendly:** the plot model has no UI types.
- **All the interactions:** pan, zoom, box zoom, axis drag, pinch, crosshair, tooltips.

```csharp
var plot = new Plot();
plot.Add.Signal(samples, sampleRate: 48_000);
plot.AutoScale();
```

```xml
<rp:PlotView Plot="{Binding Plot}" />
```

| Scatter, 1M points | Live, 4 x 100k samples/s |
|---|---|
| ![Scatter](images/scatter-1m.png) | ![Live](images/live.png) |

| 3D surface | 3D point cloud, 1M points |
|---|---|
| ![Surface](images/surface.png) | ![Point cloud](images/pointcloud.png) |

## Status

Preview. Packages and releases will be published here.

## Issues and questions

Please open an issue in this repository.

Copyright (c) 2026 Touseef Elahi. All rights reserved.
