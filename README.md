# Training 2026 — UI/UX Assignment

A dashboard recreated from the course demo using CSS Grid and vanilla JavaScript. The page supports English and Arabic, including a right-to-left layout in Arabic mode.

**Student** Bashar Kanaan    
**University ID** University ID: 202404838

Evaluation: 
7/10
1. layout is not correct. 
2. icons are not svgs. 
3. animation is not what required. 

## Features

- Responsive learning workspace with a two-row topic bar, welcome section, two animation panels, and a scrollable lesson on HTML, CSS, and JavaScript.
- Animated CSS shapes and an interactive 3D heart model with a double-beat pulse and slow automatic rotation.
- Header and floating buttons for adding numbered updates, with controls for deleting individual updates or clearing the list.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Contains the dashboard HTML, CSS, and JavaScript. |
| `assets/human-heart.gltf` and `assets/human-heart.bin` | 3D heart mesh and scene. |
| `assets/texture_0.png` | Texture used by the 3D heart model. |
| `assets/human-heart-preview.jpg` | Local poster shown while the model loads or when the 3D viewer is unavailable. |
| `Prompt.txt` | Contains the original dashboard prompt and design-refinement prompts. |

## Run locally

Open `index.html` in a browser. The 3D viewer is loaded from Google's model-viewer CDN, so an internet connection is required for the interactive model. The supplied model and poster remain local project files.
