# Robotic Arm — Interactive Showcase & Serial Tools

A static project site for exploring a 3D robotic-gripper model and a set of browser-based serial interfaces.

## Pages

- `index.html` — interactive 3D model viewer. Drag to orbit and scroll to zoom.
- `build.html` — build notes and project information.
- `manual.html` — slider-based serial command interface.
- `sequences.html` — sends named movement sequences to compatible firmware.
- `temperature.html` — reads temperature messages from a serial device.
- `history.html` — read-only serial monitor with a downloadable text log.
- `login.html` and `signup.html` — static interface pages; no authentication service is configured.

## Run and host

The site is static HTML, CSS and JavaScript. Open `index.html` locally or publish the repository with GitHub Pages.

The 3D viewer loads Three.js modules from a CDN and the GLB model from this repository, so the model viewer needs an internet connection. Serial features require a supported desktop browser with Web Serial enabled and a secure origin such as HTTPS or localhost.

## Serial connection

The manual, sequence, temperature and history pages provide baud-rate selection (9600, 57600 or 115200). The default remains 9600 to preserve the original interface behaviour.

The control pages are firmware-dependent. The manual page sends newline-terminated commands using the joint prefixes `B`, `S`, `E`, `R` and `T`, plus `V<number>` for speed and `RESET` for reset. The sequence page sends the command stored on each sequence button. Your microcontroller firmware must implement the same command protocol and baud rate; selecting a baud rate alone does not make an incompatible firmware work.

The temperature and history pages recognise incoming lines beginning with `TEMP:`. The history page is read-only and does not send movement commands.

## Important limitations

- The 3D viewer is a visual showcase; it does not control the physical arm.
- The site does not include or provision an Arduino firmware sketch.
- A live camera stream is not configured by default.
- Login and signup are presentation-only pages, not secure authentication.
- Test movement commands with the arm safely supported, clear of obstructions, and with a reliable way to remove servo power.

## Browser notes

Web Serial is not available in every browser or on every mobile device. Use a supported Chromium-based desktop browser over HTTPS or localhost, connect the correct serial device, and select the baud rate expected by its firmware.
