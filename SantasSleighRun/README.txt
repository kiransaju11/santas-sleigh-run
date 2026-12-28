SANTA'S SLEIGH RUN — ONLINE BROWSER AI EDITION
================================================

This edition removes the Python server and localhost WebSocket dependency.
Human pose detection runs in the browser using MediaPipe Tasks Vision.
Webcam frames remain on the player's device and are not uploaded to the hosting provider.

DEPLOY ONLINE (NETLIFY DROP)
1. Extract this ZIP.
2. Open https://app.netlify.com/drop
3. Drag the extracted SantasSleighRun folder (containing index.html) onto the page.
4. Wait for deployment and open the generated HTTPS URL.
5. Allow camera permission.
6. Choose Local Multiplayer (four people, one webcam) or Solo Webcam.

CAMERA REQUIREMENTS
- Camera access requires HTTPS or localhost. The deployed site uses HTTPS.
- First launch requires internet to download the MediaPipe WASM runtime and pose model.
- Inference runs on-device in the browser after download. Video is not uploaded.
- Use current Chrome or Edge. Keep the camera fixed, show full bodies including feet,
  use bright even lighting and leave visible space between players.

AI DETAILS
- MediaPipe Pose Landmarker Full model configured for up to four poses.
- Four left-to-right lanes and the existing gait estimator based on normalized ankle lift
  and alternating foot events.
- The gait estimator is experimental and needs real-world calibration. No vision model
  can guarantee perfect recognition across all cameras, lighting, clothing and occlusion.
- Browser inference may use GPU or CPU fallback. Close GPU-heavy tabs if performance is poor.

MULTIPLAYER
- One computer and one webcam; all four people appear in the same camera frame.
- Keep players in their left-to-right lanes to reduce identity swaps.
- Solo Webcam requires one person; Local Multiplayer expects four.

FILES
- index.html: complete static browser game.
- README.txt: deployment guide.
No Python, virtual environment, .bat launcher, local AI server or WebSocket backend required.
