# Optional watermark overlay

MoneyPrinterTurbo can composite one configured transparent PNG over every final video.
The overlay is applied after subtitles and before encoding, so it remains consistent
across all generated clips and does not depend on image-generation prompts.

## Configuration

Add these keys under the existing `[app]` section in `config.toml`:

```toml
watermark_enabled = true
watermark_path = "/absolute/path/to/brand-watermark.png"
watermark_position = "top_right"
watermark_width_ratio = 0.12
watermark_opacity = 1.0
watermark_margin_ratio = 0.03
```

A relative path is resolved from the MoneyPrinterTurbo repository root. Use a PNG with
an alpha channel. SVG files must be exported to PNG before rendering.

## Position and size

- `watermark_position`: `top_left`, `top_right`, `bottom_left`, or `bottom_right`.
- `watermark_width_ratio`: logo width as a fraction of the output frame width; accepted range is 0.01–0.25.
- `watermark_opacity`: multiplier applied to the PNG alpha channel; accepted range is 0–1.
- `watermark_margin_ratio`: margin as a fraction of the shorter output dimension; accepted range is 0–0.1.

The same source image is reused for every render. The engine does not generate, redraw, or modify the logo asset.

If the path is missing, the PNG is unreadable, or the file is an unhydrated Git LFS pointer,
the render fails with an actionable error instead of silently producing an unbranded video.

## Duration ceilings

The generated narration determines output duration. Before subtitles and video materials are
generated, the task pipeline checks the measured narration length against:

- Portrait (9:16): `portrait_max_duration_seconds`, default 150 seconds.
- Landscape (16:9): `landscape_max_duration_seconds`, default 600 seconds.

An over-limit task fails at the duration stage. Shorten the script and regenerate the narration.
