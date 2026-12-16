# Photo & Video AI Detector

[Open the app](https://lakshaybansal1.github.io/photo-forensic-detector/) · [Run browser checks](https://lakshaybansal1.github.io/photo-forensic-detector/checks.html)

Independent implementation inspired by a University at Albany group capstone. No team model or training data is bundled.

The browser compares decoded pixels with a 90% quality JPEG recompression. It displays mean absolute RGB differences, with gain based on the 99th percentile. High detail can produce bright regions even in untouched photos. Neither brightness nor darkness establishes authenticity. Images above six megapixels or 4096 pixels per side are scaled. Files stay on device.

Open in Safari or Chrome and choose Add to Home Screen. For local testing serve this directory on localhost with python -m http.server and open checks.html.

AI detection uses [a distilled ViT](https://huggingface.co/onnx-community/ai-image-detect-distilled-ONNX) via Transformers.js. The fake class score is uncalibrated. A score of 60% or more leans AI, 40% or less leans camera. Scores strictly between 15% and 85% are never treated as strong evidence. External resources include jsDelivr, Hugging Face and optional Wikimedia Commons samples. The two examples are smoke tests only.


[Run video checks](./video-checks.html) with a generated FFmpeg test pattern. Video mode applies the still-image model to 2–8 evenly spaced frames. Video color requires the mean and a strict majority of frames to agree. Any red frame blocks green. Other results are amber. No temporal, audio or identity analysis is performed. Accuracy on AI video has not been established.


Instagram links are references only. Open the post and share a single browser tab on supported desktops, or select a saved copy. Review the crop before sampling. Six frames are captured locally over approximately six seconds. No audio, automatic media retrieval or link-to-file verification. Screen capture and overlays can distort results.
