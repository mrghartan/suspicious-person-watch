# Suspicious person watch

Browser-based person detection for a webcam or video file. It boxes and tracks people and raises alerts on behaviour only:

- Loitering beyond a set time
- Entering a restricted zone you draw on the video
- More people than a set limit
- Anyone present during quiet hours

Familiar faces: enrol people from photos on the page. Recognised people get a green name tag and, optionally, no alerts. Face data is stored only in the browser on that device.

Notifications: choose which alerts notify you (unknown person, loitering, restricted zone, crowd, quiet hours), with a phone notification, vibration, and push to another phone through the free ntfy app, optionally with a snapshot.

Detection runs entirely in the browser with TensorFlow.js (COCO-SSD). No video leaves the device.

Live page: https://mrghartan.github.io/suspicious-person-watch/

Open it in Chrome (Android or desktop) and allow the camera.
