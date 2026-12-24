# Webcam Gesture-Based 3D Controller

A real-time, single-file Streamlit application that uses computer vision (**MediaPipe Hand Landmarker**) and **Three.js** over WebSockets to control 3D objects with natural one-hand and two-hand webcam gestures.

## Features

- **One-Hand Gestures:**
  - `OPEN_PALM`: Gentle continuous rotation (coasts smoothly to a stop when you relax your hand).
  - `HOLD_AIR`: Cradle and tilt the 3D object in mid-air following palm position, roll, and pitch.
  - `GRAB_INSPECT` (closed fist): Direct hand-orientation mapping to inspect all sides.
  - `PINCH`: Shrinks the object smoothly.
  - `POINT`: Moves the object to your fingertip position.
  - `PEACE`: Resets position, rotation, and scale to center.
- **Two-Hand Controls:**
  - Move both hands **wider apart** to scale the object up, and **closer together** to shrink it down.
  - Includes a **Calibrate 1.0x Span** button, **Lock Scale** toggle, midpoint panning, and clap-to-reset.
- **3D Viewport & CAD Tools:**
  - Built-in shapes: Axis Cube, Torus Knot, Octahedron, Pyramid (Cone), and Wireframe Sphere.
  - Custom 3D model upload: `.glb`, `.gltf`, and `.obj`.
  - Material themes (`studio`, `normal`, `blueprint`, `neon`), wireframe toggle, floor grid, soft shadows, studio lighting, bounding box, and fingertip motion trail.
  - Full mouse `OrbitControls` fallback and quick camera presets (**Front**, **Top**, **Iso**).
- **Demo & Diagnostics:**
  - Preset profiles (`Presentation`, `Precision`, `Fast Demo`), live FPS/confidence/frame-drop KPIs, gesture history log, PNG/JSON snapshot export, and a **Manual 3D Motion Test** mode.

## Tech Stack

- **Python / UI:** Streamlit
- **Computer Vision:** OpenCV, MediaPipe Tasks (`hand_landmarker.task`)
- **Real-Time Bridge:** WebSockets (`127.0.0.1:8765`)
- **3D Rendering:** Three.js (`OrbitControls`, `GLTFLoader`, `OBJLoader`)

## Setup & Usage

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
