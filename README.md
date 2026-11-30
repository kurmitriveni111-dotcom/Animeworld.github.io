# ANIMATION WORLD — integrated seven-mode build

## Deploy
1. Extract the ZIP contents directly into the root of your GitHub Pages repository.
2. Keep `index.html` and the `models/` folder together at repository root. Do not rename `models/`.
3. Replace the repository's previous `index.html` with this one, preserving your GitHub Pages branch/folder settings.
4. Publish the repository over HTTPS.
5. Open the site, choose an animation mode, then start the camera or import a photo.

## Included local model assets
- `models/AnimeGANv3_Shinkai_37.onnx` — Shinkai anime image translation (ONNX).
- `models/model_quantized.onnx` — monocular relative-depth estimation (`pixel_values` input, `predicted_depth` output), used by Anime Cinematic Scene for depth-aware fog/separation/rim effects. It is not an anime style-transfer model.
- `models/face_landmarker.task` — MediaPipe Face Landmarker task package, used by Anime Portrait Pro for face landmark tracking and local face-region refinement.

## Missing Hayao asset
The current upload did not contain `AnimeGANv3_Hayao_36.onnx`. Hayao mode first checks `models/AnimeGANv3_Hayao_36.onnx`, then tries the two public mirrors already configured in the HTML. For fully local/offline Hayao use, add that file to the `models/` folder. The mode is not falsely presented as locally bundled until the model file is present.

## Runtime dependencies
ONNX Runtime Web and MediaPipe Tasks Vision load from their public, free CDN packages at first use. The three model assets above are served from this repository. No paid API, subscription, or server inference is used. The first-use runtime libraries require an internet connection; model inference itself runs on the device. After the first load, browser caching may reduce repeat downloads, but this is not a guaranteed fully-offline package.

## Mode implementation
- Advanced Cel Anime — WebGL2 cel-shading and contour pipeline.
- Hayao — Natural Anime — AnimeGANv3 Hayao model path (local file required; online mirror fallback).
- Shinkai — Cinematic Anime — included AnimeGANv3 Shinkai ONNX model.
- Anime Portrait Pro — Shinkai model plus MediaPipe face landmarks and face-oval refinement.
- Modern TV Anime — alternate GPU toon/outline parameter pipeline.
- Anime Lighting Studio — GPU luminance-driven glow and rim-light pass.
- Anime Cinematic Scene — included relative-depth ONNX model, depth-aware atmospheric effects and vignette.

## Verification boundary
The HTML script was syntax-checked and the model file signatures/input-output metadata were inspected. Camera permissions, real-time model speed, model delegate compatibility and actual visual quality still need to be tested in a browser on the target device. If WebGPU is unsupported or an operator is unsupported, the app tries the WASM CPU execution provider; performance will vary by device.
