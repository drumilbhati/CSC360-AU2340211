# Reflection — 5 November 2026

## Topics covered

- Vector vs. raster representations: SVG and PNG
- PNG lossless compression: scanline filtering and DEFLATE
- Rasterization stages, aliasing, anti-aliasing, and raster caching
- Spatial filtering categories and convolution kernels
- Applying raster filters to SVG elements and handling image boundaries

---

## 1. How do vector (SVG) and raster (PNG) images differ?

Digital graphics rely on two fundamentally different storage models: **vector graphics**, which encode shapes through mathematical descriptions, and **raster graphics**, which store images as two-dimensional grids of individual pixels.

### Scalable Vector Graphics (SVG)

**SVG** is an XML-based vector format that models visual content as geometric primitives—such as paths, Bézier curves, circles, polygons, and coordinate transforms—rather than precomputed pixel arrays.

```xml
<svg width="200" height="200" viewBox="0 0 200 200">
  <circle cx="100" cy="100" r="60" fill="#2563eb" />
  <path d="M 50 150 L 150 50" stroke="#ffffff" stroke-width="4" />
</svg>
```

Key characteristics of SVG:
- **Resolution independence:** Because shapes are defined mathematically, the renderer recalculates pixel output dynamically for any zoom level or screen density without pixelation.
- **Document-tree control:** Every shape exists as an individual node in an XML/DOM tree, allowing CSS styling, JavaScript event listeners, and animation on specific elements.
- **Geometry-driven size:** File size depends on structural complexity (the number of paths, anchor points, and curve control handles) rather than display width and height.

### Portable Network Graphics (PNG)

**PNG** is a raster format that stores an image as a fixed `width × height` matrix of discrete pixels, building directly on 24-bit RGB and 32-bit RGBA color representations.

Key characteristics of PNG:
- **Lossless preservation:** Every original pixel value is reconstructed identically upon decoding, avoiding compression artifacts such as blurring or blocking.
- **Alpha channel support:** 32-bit RGBA PNGs preserve per-pixel transparency ($\alpha$), making them well suited for layered UI icons, overlays, and crisp cutouts.
- **Fixed native dimensions:** Scaling a PNG above its original pixel dimensions forces interpolation across neighboring pixels, producing blurred edges or stair-stepping.
- **Dimension-driven data footprint:** Uncompressed image data grows directly with pixel count (`width × height`) and color depth (bits per pixel), even when the visual scene is simple.

#### Inside PNG lossless compression

To minimize file size without discarding pixel data, PNG passes raw pixel rows through a two-stage encoding pipeline before saving:

```text
Raw RGBA Scanlines ───► Stage 1: Scanline Filtering ───► Stage 2: DEFLATE (LZ77 + Huffman)
```

1. **Scanline filtering:** Each horizontal row of pixel bytes is transformed using predictions derived from adjacent pixels (such as the pixel to the left or above). Replacing raw color values with small prediction differences creates repeated values and zero-heavy runs that compress much more effectively.
2. **DEFLATE encoding:** The filtered byte stream is compressed losslessly using **LZ77** dictionary matching (replacing repeated byte sequences with references) followed by **Huffman coding** (assigning shorter bit sequences to more frequent symbols).

### Comparing SVG and PNG

| Property | SVG (Vector) | PNG (Raster) |
|---|---|---|
| **Core representation** | XML tree of geometric shapes and paths | 2D grid of discrete RGB / RGBA pixels |
| **Scaling behavior** | Recalculates cleanly at any size or DPI | Enlarging past native dimensions softens or blurs details |
| **Editing granularity** | Individual shapes can be styled, animated, or scripted | Modifications update pixel buffer values |
| **Primary size drivers** | Number of paths, vertices, and curve complexity | Pixel dimensions (`width × height`) and bit depth |
| **Transparency** | Supported via element `opacity`, `fill-opacity`, and alpha | Supported via 32-bit RGBA alpha channel |
| **Common use cases** | Logos, icons, UI diagrams, scalable charts | Screenshots, pixel artwork, transparent UI sprites |

---

## 2. How does rasterization convert geometry into pixels?

Display hardware renders output on a physical grid of discrete pixels, whereas vector graphics and 3D models live in continuous mathematical coordinate spaces. **Rasterization** bridges that gap by turning geometric descriptions—whether SVG paths, font glyphs, or polygon meshes—into concrete pixel values inside a framebuffer.

### Main stages of rasterization

```text
┌────────────────────────────────────┐
│  Geometric / Vector Description    │
└─────────────────┬──────────────────┘
                  ▼
┌────────────────────────────────────┐
│ 1. Coordinate Transformation       │  Map scene coordinates to viewport pixel space
└─────────────────┬──────────────────┘
                  ▼
┌────────────────────────────────────┐
│ 2. Scan Conversion & Coverage      │  Determine which grid pixels overlap the geometry
└─────────────────┬──────────────────┘
                  ▼
┌────────────────────────────────────┐
│ 3. Shading & Alpha Blending        │  Compute pixel colors and composite transparency
└─────────────────┬──────────────────┘
                  ▼
┌────────────────────────────────────┐
│     Final Discrete Pixel Buffer    │
└────────────────────────────────────┘
```

1. **Coordinate transformation:** Converts scene or mathematical coordinates into screen coordinates according to viewport dimensions, pan offsets, and zoom factor.
2. **Scan conversion and coverage:** Determines which discrete pixel cells intersect or lie within each geometric boundary.
3. **Shading and blending:** Assigns color and opacity values to the covered pixels and blends translucent shapes with existing background values in the target buffer.

### Aliasing and anti-aliasing

If a rasterizer decides pixel membership solely by checking whether each pixel's center point lies inside a shape, boundaries are reduced to binary on/off decisions. Along diagonal lines and curves, this produces jagged, staircase-like edges known as **aliasing**.

```text
Binary center sampling (Aliasing)        Multi-sample / fractional coverage (Anti-aliased)
┌───┬───┬───┬───┐                        ┌───┬───┬───┬───┐
│ █ │ █ │   │   │                        │ █ │ ▓ │ ░ │   │
├───┼───┼───┼───┤   (Abrupt step edges)  ├───┼───┼───┼───┤   (Smooth edge transition)
│   │ █ │ █ │   │                        │ ░ │ █ │ ▓ │ ░ │
└───┴───┴───┴───┘                        └───┴───┴───┴───┘
```

Anti-aliasing improves boundary quality by gathering richer sub-pixel information:
- **Supersampling (SSAA):** Evaluates the scene at a higher internal resolution (multiple samples per pixel) and averages the samples down to produce the final pixel color.
- **Multi-sample anti-aliasing (MSAA):** Tests coverage at multiple sub-pixel sample points per pixel to smooth geometric edges while shading interior regions more efficiently.
- **Fractional coverage:** Computes the exact fraction of a pixel's area covered by a shape and uses that proportion to modulate its alpha ($\alpha$) contribution during blending.

### Caching rasterized content

Re-rasterizing intricate vector graphics on every frame or repaint cycle can consume significant CPU or GPU time. Graphics engines mitigate this overhead by pre-rendering static SVG subtrees into off-screen **bitmap caches** or **GPU textures** sized for the current display density.

This introduces a classic **memory-versus-computation trade-off**: storing the cached pixel buffer consumes additional RAM or VRAM, but subsequent redraws become fast texture blits rather than full geometric recalculations.

---

## 3. How do spatial filters process rasterized images?

Once an image exists in raster form—either natively as a PNG or after vector rasterization—its pixel intensities can be modified using **spatial filters**. As introduced in earlier filtering work, a small matrix of weights called a **kernel** (or filter mask) slides across every pixel and combines values within its local neighborhood (such as a $3 \times 3$ window).

### Common spatial filter categories

| Category | Representative filters | Mechanism | Visual effect |
|---|---|---|---|
| **Smoothing (Low-pass)** | Box, Gaussian | Weighted average of neighboring intensities | Reduces high-frequency noise and softens sharp transitions |
| **Order-statistic (Non-linear)** | Median | Replaces center pixel with the sorted neighborhood median | Removes salt-and-pepper noise while keeping edges intact |
| **Edge detection (High-pass)** | Sobel, Laplacian | Computes first- or second-order intensity derivatives | Isolates boundaries and steep local intensity changes |

#### Example 3 × 3 filter kernels

```text
Box Smoothing (1/9)     Gaussian Approx. (1/16)     Sobel Gx (x-Gradient)         Laplacian (4-Neighbor)
┌────┬────┬────┐        ┌────┬────┬────┐            ┌────┬────┬────┐              ┌────┬────┬────┐
│  1 │  1 │  1 │        │  1 │  2 │  1 │            │ -1 │  0 │  1 │              │  0 │  1 │  0 │
├────┼────┼────┤        ├────┼────┼────┤            ├────┼────┼────┤              ├────┼────┼────┤
│  1 │  1 │  1 │        │  2 │  4 │  2 │            │ -2 │  0 │  2 │              │  1 │ -4 │  1 │
├────┼────┼────┤        ├────┼────┼────┤            ├────┼────┼────┤              ├────┼────┼────┤
│  1 │  1 │  1 │        │  1 │  2 │  1 │            │ -1 │  0 │  1 │              │  0 │  1 │  0 │
└────┴────┴────┘        └────┴────┴────┘            └────┴────┴────┘              └────┴────┴────┘
```

- **Box and Gaussian filters:** Both smooth images by blending nearby pixel values, though a Gaussian kernel weights center pixels more heavily than distant corners for a more natural blur.
- **Median filter:** Instead of multiplying by weights, it sorts all pixel values in the neighborhood and picks the middle value. Because extreme outliers sit at the ends of the sorted list, isolated impulse spikes disappear without smearing step edges.
- **Sobel and Laplacian filters:** **Sobel** pairs horizontal ($G_x$) and vertical ($G_y$) gradient masks to detect directional edges, whereas **Laplacian** measures second-order intensity curvature to highlight sharp boundaries regardless of orientation.

---

## 4. Applying spatial filters to SVG and handling image boundaries

### How SVG executes pixel-based filter effects

Although SVG represents shapes mathematically, it supports pixel-domain effects through elements such as `<filter>` and `<feGaussianBlur>`:

```xml
<defs>
  <filter id="softBlur">
    <feGaussianBlur stdDeviation="4" />
  </filter>
</defs>

<rect x="20" y="20" width="120" height="80" fill="#10b981" filter="url(#softBlur)" />
```

Because spatial convolution requires discrete neighborhood pixel values rather than continuous curve equations, the renderer automatically bridges vector and raster pipelines:

```text
SVG Vector Element ──► Rasterize to Off-Screen Buffer ──► Apply Spatial Kernel ──► Composite onto Scene
```

In this way, vector geometry can incorporate blurs, drop shadows, and lighting effects while still relying on raster processing internally.

### Boundary handling strategies

When a convolution kernel is centered on a pixel along the top, bottom, left, or right edge of an image, part of the kernel extends outside the valid pixel array. Boundary rules supply virtual neighbor values so the filter neither reads out-of-bounds memory nor shrinks the image dimensions.

Given a border pixel row starting at `[ 10, 20, 30 ]`, each strategy fills the missing left slot differently:

```text
Zero padding:       [  0 ] | 10   20   30
Edge clamping:      [ 10 ] | 10   20   30
Mirror reflection:  [ 20 ] | 10   20   30
```

| Strategy | Rule for out-of-bounds positions | Border behavior / trade-off |
|---|---|---|
| **Zero padding** | Treats missing neighbors as `0` | Simple to implement, but can darken edges during smoothing or trigger false boundary edges |
| **Edge clamping** | Replicates the nearest border pixel outward | Preserves border brightness and avoids dark framing artifacts |
| **Mirror reflection** | Reflects interior pixel values across the image border | Maintains natural local gradients and color continuity near edges |

---

## Key takeaways

| Concept | Representation / Mechanism | Core purpose |
|---|---|---|
| **SVG** | XML geometric tree (paths, curves, attributes) | Resolution-independent rendering and element-level interactivity |
| **PNG** | 2D pixel grid with scanline filtering + DEFLATE | Lossless storage with full RGBA transparency at fixed dimensions |
| **Rasterization** | Coordinate mapping, coverage testing, and blending | Converts mathematical geometry into discrete screen or buffer pixels |
| **Anti-aliasing** | SSAA, MSAA, and fractional pixel coverage | Reduces jagged stair-step artifacts along diagonal and curved edges |
| **Raster caching** | Off-screen bitmap or texture reuse | Avoids repeated vector rasterization at the cost of extra memory |
| **Spatial filters** | Kernel convolution (Box, Gaussian, Sobel, Laplacian) & Median | Smooths images, removes impulse noise, or highlights intensity edges |
| **SVG filter pipeline** | Temporary rasterization followed by spatial filtering | Enables pixel-domain effects such as `<feGaussianBlur>` on vector shapes |
| **Boundary handling** | Zero padding, edge clamping, mirror reflection | Safely evaluates convolution kernels along image edges |
