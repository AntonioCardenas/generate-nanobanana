# Nano Banana 3

Google's flagship high-efficiency image generation, editing, and visual-layering model (GA December 8, 2026) — the primary workhorse across `1K`, `2K`, `4K`, and **`8K`** resolutions. Retains Flash-tier pricing (`$0.0336` at `1K`, `$0.0504` at `2K`, `$0.113` at `4K`, `$0.3402` at `8K`) while adding **native RGBA alpha transparency**, **3–6 layer decomposition**, **object segmentation**, **promptable dense visual perception** (instance masks, metric depth, 3D surface normals), **direct `2K`/`4K`/`8K` upsampling**, **editable layered SVG generation**, and **hard binary-mask editing**, alongside panoramic ratios (`1:4`, `4:1`, `1:8`, `8:1`), video-to-image inputs, up to 14 reference images, and Google Web + Image Search grounding.

| Field | Value |
|---|---|
| Model ID | `gemini-nano-banana-3` |
| Provider | Gemini API (Google AI Studio Paid tier — no Free tier) |
| API | Interactions API — `client.interactions.create` (`v1` for standard image gen/edit; `v1beta` for alpha `background`, layer decomposition, segmentation, dense perception, `upscale`, `svg_layering`, and hard masks) |
| Method | Sync — one call, one reply (supports stateful multi-turn via `previous_interaction_id`, except `svg_layering`) |
| Token limits | `131,072` input / `65,536` output |
| Inputs / Outputs | **In:** Text, Image (up to 14 refs), Video (Files API or YouTube URI) · **Out:** Image (1 or multiple layers/cutouts, plus `image/svg+xml` in `svg_layering`) and Text |
| API key | `GEMINI_API_KEY` env var |
| Docs | https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3 |
| Cost (Standard) | `$0.0336` (`1K`, 1,120 tok), `$0.0504` (`2K`, 1,680 tok), `$0.113` (`4K`, 3,780 tok), `$0.3402` (`8K`, 11,340 tok) at `$30 / 1M` image output tokens + `$1.50 / 1M` input tokens + `$7.50 / 1M` text & thinking tokens (Batch is 50% less) — quote current pricing from https://ai.google.dev/gemini-api/docs/pricing and get approval before every call (see `SKILL.md`, Rules) |

`gemini-nano-banana-2.1` remains available with no announced shutdown date (`models/nano-banana-2.md`), while `gemini-nano-banana-3` is Google's default recommendation for all new standard, `8K`, alpha-transparent, layered, and mask-constrained image workflows.

## Request (Python, `google-genai` SDK — Bounded End-to-End Deadline)

Complex `4K`/`8K` renders at `thinking_level="high"`, multi-layer decompositions, direct `4K`/`8K` upsampling, and `svg_layering` can take several minutes; give those calls a `total_budget_s >= 300.0` and bind `types.HttpOptions(timeout=timeout_ms)` from a single `time.monotonic()` deadline:

```python
import base64
import mimetypes
import time
from pathlib import Path
from google import genai
from google.genai import types
# Helpers from references/prompt-engineering.md:
# validate_interaction_request, call_with_remaining_budget, atomic_write_verified_bytes

total_budget_s = 300.0  # >= 300s recommended for 4K/8K, high thinking, decomposition, upscale, or svg_layering
deadline = time.monotonic() + total_budget_s

def make_v1beta_client(timeout_ms: int) -> genai.Client:
    return genai.Client(http_options=types.HttpOptions(api_version="v1beta", timeout=timeout_ms))

input_parts = [{"type": "text", "text": prompt}]
for ref_path in ref_paths:  # up to 14 refs (up to 4 characters + 10 high-fidelity objects)
    raw = Path(ref_path).read_bytes()
    if raw.startswith(b"\x89PNG\r\n\x1a\n"):
        mime_type = "image/png"
    elif raw.startswith(b"\xff\xd8\xff"):
        mime_type = "image/jpeg"
    elif raw[:4] == b"RIFF" and raw[8:12] == b"WEBP":
        mime_type = "image/webp"
    else:
        mime_type, _ = mimetypes.guess_type(str(ref_path))
    if mime_type not in {"image/png", "image/jpeg", "image/webp", "image/heic", "image/heif"}:
        raise ValueError(f"Unsupported reference MIME {mime_type} for {ref_path}")
    input_parts.append({
        "type": "image",
        "data": base64.b64encode(raw).decode("utf-8"),
        "mime_type": mime_type,
    })

create_kwargs = {
    "model": "gemini-nano-banana-3",
    "input": input_parts,
    "generation_config": {
        "thinking_level": "medium",  # "minimal" | "medium" (default) | "high"
    },
    "response_format": {
        "type": "image",
        "image_size": "2K",          # "1K" (default) | "2K" | "4K" | "8K"
        "aspect_ratio": "16:9",      # 1:1, 16:9, 9:16, 4:3, 3:4, 3:2, 2:3, 4:5, 5:4, 21:9, 1:4, 4:1, 1:8, 8:1
        "mime_type": "image/png",    # "image/png" | "image/jpeg" (defaults to jpeg when opaque and unset)
    },
}
validate_interaction_request(create_kwargs)

interaction = call_with_remaining_budget(
    lambda c: c.interactions.create(**create_kwargs),
    deadline=deadline,
    client_factory=make_v1beta_client,
)
if not getattr(interaction, "output_image", None) or not interaction.output_image.data:
    raise RuntimeError(f"No image returned: {getattr(interaction, 'output_text', '')}")

atomic_write_verified_bytes(
    out_path,
    base64.b64decode(interaction.output_image.data),
    deadline=deadline,
)
```

---

## Specialist `v1beta` Workflows (`gemini-nano-banana-3` Only)

All seven workflows below require `api_version="v1beta"` (`types.HttpOptions(api_version="v1beta", timeout=timeout_ms)`).

### 1. Native Alpha Transparency (`response_format.background`)
Generate true RGBA cutouts, stickers, UI icons, or alpha-preserving edits:
- `"background": "transparent"` — forces RGBA PNG (`"mime_type": "image/jpeg"` is invalid and returns `400 INVALID_ARGUMENT`).
- `"background": "opaque"` — forces an opaque background even when editing an RGBA PNG input.
- `"background": "auto"` (default) — picks transparent (`image/png`) or opaque (`image/jpeg`) from prompt + input alpha.
- **Prompting guardrails:** Never mention `"checkerboard"`, `"white background"`, `"black background"`, or `"solid background"` when `"background": "transparent"` is set (prevents painted checkerboards or halo fringes). When computing tight sprite bounds, treat `alpha < 16` as empty.

```python
alpha_kwargs = {
    "model": "gemini-nano-banana-3",
    "input": "A brushed-brass mechanical compass icon with crisp silhouette edges, zero white outline, zero outer glow, and zero drop shadow.",
    "response_format": {
        "type": "image",
        "background": "transparent",
        "mime_type": "image/png",
        "aspect_ratio": "1:1",
        "image_size": "2K",
    },
}
```

### 2. Layer Decomposition (3–6 Full-Canvas Registered PNG Layers)
Splits a composite scene or poster into `Layer 0` (clean inpainted opaque background) plus `Layers 1..N` (foreground objects/lettering on full-canvas transparent RGBA PNGs at their exact original pixel coordinates):
- **Critical config:** Omit `response_format.background` or set `"auto"` (setting `"transparent"` makes Layer 0 transparent too!), set `"mime_type": "image/png"`, match the source `aspect_ratio`, use `"thinking_level": "high"` for dense layouts, and iterate `interaction.steps` to save every returned `image` block:

```python
layer_idx = 0
for step in interaction.steps or []:
    if step.type == "model_output":
        for block in step.content or []:
            if block.type == "image" and block.data:
                atomic_write_verified_bytes(
                    out_dir / f"{stem}_layer_{layer_idx}.png",
                    base64.b64decode(block.data),
                    deadline=deadline,
                )
                layer_idx += 1
```

### 3. Object Segmentation (Single, Multi-Object & Visual-Markup Cutouts)
Pair `"background": "transparent"` + `"mime_type": "image/png"` with an explicit target list. To disambiguate crowded shelves or duplicate items, pass the **clean original as Image 1** and a copy with a bold red box/circle around the target as **Image 2**, instructing the model to extract the marked item from Image 1 without any red markup bleed.

### 4. Promptable Dense Visual Perception (Instance Masks, Metric Depth & 3D Normals)
Request lossless `"mime_type": "image/png"` with `"thinking_level": "high"` to generate pixel-aligned maps:
- **Dense instance segmentation:** Distinct flat solid RGB colors per object on a `#000000` background, zero gradients or borders.
- **Steerable monocular metric depth:** Continuous metric rainbow gradient (`0m` black -> `infinity` white), steerable via natural language (e.g., *"ignore glass and predict depth of the scene behind it"* vs. *"treat glass as opaque"*).
- **Camera-space 3D surface normals:** `R = (1 - nx)/2 * 255`, `G = (1 + ny)/2 * 255`, `B = (1 + nz)/2 * 255` (`+Z` camera-facing = `(128, 128, 255)`).

### 5. Direct Upsampling (`image_config.task = "upscale"`)
Upscales `1` to `14` images to `"2K"` (default), `"4K"`, or `"8K"` while preserving composition and aspect ratio:
- **Image-only `input` (no text prompt):** Pass `1..14` image blocks in `input` with **zero text blocks** (or pass `previous_interaction_id` to upscale the prior turn). Any user text returns `400 INVALID_ARGUMENT`.
- **Omit `aspect_ratio` & `tools`:** Setting `aspect_ratio` or `tools` returns `400 INVALID_ARGUMENT`.
- **`8K` requires a `>= 2K` input:** There is no direct `1K -> 8K` single-hop upsampler (`400 INVALID_ARGUMENT`). Chain `1K -> 2K` first, then upscale the `2K` output to `8K`.

```python
upscale_kwargs = {
    "model": "gemini-nano-banana-3",
    "input": [{"type": "image", "mime_type": "image/png", "data": image_b64}],
    "generation_config": {"image_config": {"task": "upscale"}},
    "response_format": {"type": "image", "image_size": "4K", "mime_type": "image/png"},
}
```

### 6. Editable Layered SVG Generation (`image_config.task = "svg_layering"`)
Generates a self-contained editable `image/svg+xml` (with live `<text>` and `<g>` groups) plus a flattened PNG preview in `interaction.steps`:
- **Single-turn only & no tools:** Omit `previous_interaction_id` and `tools`. Pass `response_modalities=["text", "image"]` and inspect `item.mime_type` (`"svg"` in `mime_type` -> `.svg`, else preview `.png`). Billed at standard Nano Banana 3 text (`$7.50/1M`) + image (`$30/1M`) token rates.

```python
svg_kwargs = {
    "model": "gemini-nano-banana-3",
    "input": prompt,
    "response_modalities": ["text", "image"],
    "generation_config": {"image_config": {"task": "svg_layering"}, "thinking_level": "medium"},
    "response_format": {"type": "image", "aspect_ratio": "3:4", "image_size": "2K"},
}
```

### 7. Hard Mask-Based Editing (`reference_type: "base_image"` & `"mask"`)
Restricts edits strictly to white pixels (`> 127`) of a binary PNG mask while preserving black pixels (`<= 127`) untouched:
- Tag the base photo with `annotations=[{"type": "image_metadata", "reference_type": "base_image"}]` and a matching-dimension lossless **`image/png`** binary mask with `annotations=[{"type": "image_metadata", "reference_type": "mask"}]` (`image/jpeg` masks fail with `400 INVALID_ARGUMENT`; apply EXIF orientation before building masks for camera JPEGs). `base_image` must be between `512x512` and the `2K` patch budget (`<= 8:1` ratio).

```python
mask_kwargs = {
    "model": "gemini-nano-banana-3",
    "input": [
        {
            "type": "image",
            "mime_type": "image/png",
            "data": base_b64,
            "annotations": [{"type": "image_metadata", "reference_type": "base_image"}],
        },
        {
            "type": "image",
            "mime_type": "image/png",
            "data": mask_b64,
            "annotations": [{"type": "image_metadata", "reference_type": "mask"}],
        },
        {"type": "text", "text": prompt},
    ],
    "response_modalities": ["text", "image"],
    "generation_config": {"thinking_level": "medium"},
    "response_format": {"type": "image", "mime_type": "image/png", "image_size": "2K"},
}
```

---

## Multi-Turn Chaining, Search Grounding & Video-to-Image

- **Multi-turn edits (`previous_interaction_id`):** Supported across standard generation, transparent PNG edits, and `upscale` (not `svg_layering`). Log `interaction.id` in `response_id` in every `.json` sidecar.
- **Google Web & Image Search grounding:** `tools=[{"type": "google_search", "search_types": ["web_search", "image_search"]}]` (`5,000` free queries/month shared across Gemini 3+, then `$14 / 1,000` queries; display `search_suggestions` from `google_search_result` when using `image_search`). Not supported with `upscale` or `svg_layering`.
- **Video-to-image:** Pass `{"type": "video", "uri": "https://www.youtube.com/watch?v=...", "mime_type": "video/mp4"}` (or a Files API URI) plus a text prompt in `input` to synthesize posters, thumbnails, or visual summaries from video frames.

## Notes

- **Area-defined resolution tiers (`8K` = `11,340` tokens):** `gemini-nano-banana-3` defines tiers by pixel area (`1:1` at `8K` = `8192x8192`; `16:9` at `8K` = `10880x6120`, ~66.6 MP; `8:1` at `8K` = `22528x2816`).
- **Omit `max_output_tokens`, `temperature`, and `top_p`:** `max_output_tokens` is unsupported on Nano Banana image models and can truncate/fail requests; `temperature` and `top_p` are deprecated on the Interactions API. Control quality vs. latency via `thinking_level` (`"minimal"`, `"medium"`, `"high"`) and `image_size`.
- **When to still pick Nano Banana Pro (`gemini-3-pro-image`):** Nano Banana 3 supports up to 4 character references + 10 object references (`14` total). When a job requires **5 characters** or **dedicated style-reference slots (up to 3)**, route to `models/nano-banana-pro.md`.
