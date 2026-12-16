# Spectra — Live Concert Audio Visualizer 🌌🎵

Spectra is a high-end, immersive web-based music visualizer that synthesizes ambient electronic tracks using the Web Audio API and renders reactive soundwaves, frequency spectra, and particle fireworks in real time. Designed with a dark concert-visuals aesthetic, frosted glassmorphism, and smooth micro-interactions.

---

## ✨ Key Features

1. **Procedural Web Audio Engine:** Generates 3 distinct electronic tracks (Chill Ambient, Synthwave, Deep Groove) from 92 to 124 BPM using custom oscillators, noise buffers, and filters—**zero audio files required**.
2. **Precision Look-Ahead Scheduler:** Sample-accurate micro-timing for solid rhythmic performance.
3. **Full-Screen Canvas Visualizer (3 Modes):**
   - **Mode 1 (Mirrored Bars):** Symmetric frequency spectrum with rounded caps and soft neon glows.
   - **Mode 2 (Radial Ring):** Circular audio halo radiating outward that pulses dynamically with low-end bass energy.
   - **Mode 3 (Particle Fireworks):** Explosive particle emitter shooting glowing energy sparks outward on every beat.
4. **Real-Time Beat Detector:** Automatically senses bass energy surges above running averages, triggering background flashes, stage ring shakes, and live estimated BPM calculations.
5. **Microphone Mode (Zero Feedback):** Visualizes live microphone input securely using `getUserMedia`, routed exclusively to the visualizer analyzer through a zero-gain node (`gain = 0`) to prevent speaker feedback.
6. **Customization & Controls:**
   - **4 Color Themes:** Aurora, Cyberpunk, Emerald Cosmos, and Solar Amber.
   - **Keyboard Shortcuts:** Press `1`, `2`, `3` to switch visualizer modes; `Spacebar` to Play/Pause.
   - **Auto-Hide UI:** Fades out controls after 3 seconds of mouse inactivity for distraction-free concert immersion.
   - **Fullscreen Toggle:** One-click full immersion mode.

---

## 🚀 Running Locally

1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Safari, Firefox, Edge), or run a local static server:
   ```bash
   npx serve .
   ```
3. Click the big **Play** button to ignite the concert stage!

---

## 🌐 Publishing to GitHub Pages

You can publish Spectra for free in under 2 minutes using GitHub Pages:

1. Create a new public repository on [GitHub](https://github.com/new) named `spectra`.
2. Initialize git and push your code in your project folder:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Initial release of Spectra visualizer"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/spectra.git
   git push -u origin main
   ```
3. Go to your repository on GitHub and click on **Settings** > **Pages**.
4. Under **Build and deployment**, set **Source** to `Deploy from a branch`, and select branch `main` with folder `/ (root)`.
5. Click **Save**. Within 60 seconds, GitHub will provide your live public URL (`https://YOUR_USERNAME.github.io/spectra/`).

---

## 🎤 3-Minute Live Demo Script

### **Minute 1: The Ambient Awakening (0:00 - 1:00)**
* **Action:** Open `index.html` on screen. Point out the minimalist obsidian stage, aurora background glows, and floating glass dock.
* **Talking Points:** *"Welcome to Spectra—a live electronic concert visualizer built entirely with vanilla web technologies and the Web Audio API. Notice there are no MP3 files loaded; everything you hear and see is generated live in your browser."*
* **Action:** Click the big **Play** button. Switch to Mode 1 (Bars).
* **Talking Points:** *"Here is Mode 1: Mirrored frequency bars with logarithmic scaling so bass and crisp highs balance harmoniously."*

### **Minute 2: Neon Beats & Particle Fireworks (1:00 - 2:00)**
* **Action:** Switch tracks to **02. Synthwave** using the track picker or keyboard. Switch theme to **Cyberpunk**. Switch visualizer mode to **Mode 2 (Ring)**.
* **Talking Points:** *"Let's switch to Synthwave. Notice how the color palette shifts instantly. Now let's switch to Mode 2: A radial frequency ring that pulses in sync with the bass."*
* **Action:** Switch to **Mode 3 (Particles)** and press `Spacebar` to pause/resume. Mention keyboard shortcuts (`1`, `2`, `3`).
* **Talking Points:** *"In Mode 3, our real-time beat detector catches bass energy spikes, flashing the background, shaking the stage ring, and emitting particle fireworks outward on every beat."*

### **Minute 3: Microphone Mode & Full Immersion (2:00 - 3:00)**
* **Action:** Click **🎤 Mic** in the track picker. Allow microphone permissions. Clap or speak into the mic to show real-time voice visualization.
* **Talking Points:** *"Finally, Spectra features a secure Microphone mode. It visualizes your voice or external music in real time, routed through a zero-gain safety buffer to guarantee zero speaker feedback."*
* **Action:** Move mouse away to demonstrate the 3-second **Auto-Hide UI** fading into distraction-free concert mode. Click **Fullscreen**.
* **Talking Points:** *"After three seconds of inactivity, the UI auto-hides for pure concert immersion. Thank you for experiencing Spectra."*
