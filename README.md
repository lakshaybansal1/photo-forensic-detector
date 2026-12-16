# Photo Forensic Detector

[Open the app](https://lakshaybansal1.github.io/photo-forensic-detector/) · [Run browser checks](https://lakshaybansal1.github.io/photo-forensic-detector/checks.html)

Independent implementation inspired by a University at Albany group capstone. No team model or training data is bundled.

The browser compares decoded pixels with a 90% quality JPEG recompression. It displays mean absolute RGB differences, with gain based on the 99th percentile. High detail can produce bright regions even in untouched photos. Neither brightness nor darkness establishes authenticity. Images above six megapixels or 4096 pixels per side are scaled. Files stay on device.

Open in Safari or Chrome and choose Add to Home Screen. For local testing serve this directory on localhost with python -m http.server and open checks.html.
