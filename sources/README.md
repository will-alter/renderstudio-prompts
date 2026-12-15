# Canonical thumbnail sources

## Exterior

- [exterior-original.webp](exterior-original.webp) — original Enscape rendering, 2048 × 1152 pixels, supplied by the library owner on 15 December 2026.
- Original filename: `Enscape_2026-11-11-16-42-38.webp`.
- SHA-256: `2760a81626b0038b5506bc9970ad7b19f54f34ecd82b06fd6f9ae0f0412e31fe`.

This is the common source for the exterior prompt-library example series. The uploaded file is preserved byte-for-byte.

## Preset development workflow

1. Draft new exterior presets according to the studio guidelines and the established library format.
2. As part of drafting or revising a preset, automatically run a test generation using the canonical original exterior rendering when it is available to the image-generation tool. Use the complete draft prompt and the source image; do not use a previously enhanced result as the source. Do not wait for a separate request to run the initial test.
3. Present the draft and test result for review. For revisions, test again from the same original source. Preserve the original camera, framing and aspect ratio.
4. Publish a preset only after the owner approves it. Use an approved result as its optional 640 × 360 WebP thumbnail, preserving framing and color. Associate the thumbnail path with the stable preset ID in `prompts.json`.
5. Keep the source file separate from the thumbnails. These images are for preset development and visual comparison, not automatic inputs to ordinary renderstudio generation or Auto-prompt requests.

If the original cannot be supplied to the image-generation tool in a future session, request that it be attached rather than substituting another image or silently regenerating from an enhanced version.

Equivalent canonical sources may be added for interior and aerial presets when approved. Use only images cleared for publication in this public repository.
