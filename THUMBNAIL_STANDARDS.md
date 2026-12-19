# Shared library thumbnail standards

Use the established canonical exterior Enscape rendering for exterior prompt examples. Use the canonical interior dining-room Enscape rendering (original filename `Enscape_2026-11-11-16-59-04.jpg`, showing a timber ceiling, long dining table and glazing on both sides) for interior prompt examples.

Generate every example directly from its original Enscape rendering, never from a previously enhanced example. Preserve camera, framing, aspect ratio and architectural design. Export thumbnails at 640 × 360 pixels, 16:9, optimized WebP, without cropping or source metadata. Store only optimized thumbnails in `thumbnails/` and associate them by prompt ID in `prompts.json`. Keep full-resolution canonical originals exclusively in the private `will-alter/architectural-render-studio` repository under `private/prompt-library/sources/`, never in the public shared prompt library. Thumbnails are illustrative browsing references, not generation inputs.
