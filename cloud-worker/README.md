# Pocket Mocap Stage 6.1 cloud worker

**Status: integration scaffold only. This folder does not yet contain a runnable virtual try-on inference worker.**

The browser page at `/stage6-1-test.html` expects a Gradio Space exposing API name `/tryon` with these named inputs:

- `video`
- `front_garment`
- `side_garment`
- `back_garment`
- `motion_json`
- `preferred_view`

The first output should be a Gradio Video result (or a public HTTPS URL to an MP4).

## Why the model is not bundled here yet

The upstream SwiftTry code expects prepared video, masked video, mask video, DWPose video, and garment image assets. It also depends on several pretrained checkpoints. Its upstream requirements pin PyTorch 2.0.1 and Gradio 3.41.2, while the current Hugging Face ZeroGPU environment documents Gradio 4+ and PyTorch 2.8+ support. Simply copying upstream `requirements.txt` into a ZeroGPU Space is not a valid deployment.

The existing Pocket Mocap Stage 5 JSON cannot be passed as the complete SwiftTry preprocessing output: its segmentation mask describes the whole person, not the shirt region, and it does not include SwiftTry's masked video or DWPose video.

## Required implementation work

1. Select and verify a compatible inference backend and model license.
2. Build person parsing / garment-region segmentation that distinguishes shirt, arms, hands, face, and trousers.
3. Generate SwiftTry-compatible masked video and pose video (or adapt the model to a documented alternative input contract).
4. Port and test dependencies against the current ZeroGPU runtime.
5. Implement the `/tryon` Gradio API and return a video output.
6. Test a short sample for garment fidelity, arm occlusion, background preservation, temporal flicker, queue behavior, and quota usage.

## Deployment

Create a new **Gradio** Space and select **ZeroGPU** hardware in its settings. A free personal account must meet Hugging Face's eligibility requirements; current documented quota is 5 GPU minutes/day. Keep the Space and its model weights private where licensing and account options permit. Do not put Hugging Face tokens in the browser page or this public repository.

Do not upload private source footage to an unverified Space. The browser uploads the selected video and garment references to the Space when the user grants consent and starts processing.

## References

- SwiftTry source: https://github.com/VinAIResearch/SwiftTry
- SwiftTry weights: https://huggingface.co/NMHung/SwiftTry
- SwiftTry paper/project: https://swift-try.github.io/
- ZeroGPU docs: https://huggingface.co/docs/hub/spaces-zerogpu
- Spaces creation and visibility: https://huggingface.co/docs/hub/spaces-overview
