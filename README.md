# Drone FPV Simulator

Browser-based 3D FPV-style drone simulator. Open the deployed site in Chrome or another modern browser.

## Maps
- **City** — fly between buildings.
- **Park** — trees and open spaces.
- **Desert Canyon** — canyon terrain and rock obstacles.

## Controls

### Keyboard and mouse
- Mouse: look / turn
- W / S: forward / back
- A / D: slide left / right
- Space / Shift: climb / descend
- Q / E: yaw left / right
- R: reset flight
- Esc: pause

### USB / Bluetooth controller
Connect a gamepad or a radio transmitter that presents itself to Windows as a standard USB HID gamepad, then press a button or move a stick. The page uses the browser Gamepad API.

- Left stick horizontal: yaw
- Left stick vertical: throttle / climb / descend
- Right stick vertical: forward / back
- Right stick horizontal: strafe
- Start button: pause

Controller axis layouts vary. The browser must detect the device as a gamepad; a transmitter that exposes only a serial/USB configuration interface will not work through this browser input layer.

## Important hardware limitation
This is a **simulator**, not a flight-controller link. It does not send motor commands to a real quadcopter, bind to an RC receiver, or replace a flight controller. Real aircraft control requires compatible radio equipment, a flight controller, failsafe configuration, and a separate supported integration. Do not test real aircraft with this page.

## Deployment
GitHub Pages can host this static site. The repository includes a GitHub Actions Pages workflow; configure the repository's Pages source to **GitHub Actions** in Settings → Pages if it is not already enabled.
