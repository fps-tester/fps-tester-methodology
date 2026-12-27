# FPS Tester — Browser Frame Rate & Display Diagnostics Methodology

Official technical documentation for **[fps-tester.com](https://fps-tester.com)** — a 100% client-side, zero-install web utility for measuring live frame rate (FPS), 1% Low FPS, frame-time jitter, monitor refresh rate, and WebGL rendering stability.

## Why Browser-Based Diagnostics?
Traditional hardware overlays require executable downloads and elevated system permissions. **FPS Tester** runs entirely locally inside the browser sandbox using standard Web APIs—with no software installation, no account login, and no server-side data collection.

## Measurement Methodology

### 1. Frame Time & Live FPS
Frame intervals ($\Delta t$) are sampled directly inside the browser compositor loop using `window.requestAnimationFrame()` paired with high-resolution timestamps from `performance.now()`:

- **Frame Time (ms):** $\Delta t_i = t_i - t_{i-1}$
- **Instantaneous FPS:** $\text{FPS}_i = \frac{1000}{\Delta t_i}$
- **Rolling Average FPS:** Computed across a sliding window of recent frame intervals to smooth out single-frame spikes while remaining responsive to real drops.

### 2. 1% Low FPS & Frame Stability
Average FPS alone hides micro-stutters. To measure real-world smoothness, frame times in the active sample window are sorted from slowest (longest $\Delta t$) to fastest:

- **1% Low FPS:** Calculated from the slowest 1% of frame times in the sample buffer, highlighting hitches, garbage-collection pauses, or GPU bottlenecks.
- **Frame Jitter (ms):** Measured as the variance / average deviation between consecutive frame intervals ($|\Delta t_i - \Delta t_{i-1}|$). Lower jitter indicates steadier frame pacing.

### 3. Browser VSync & Refresh Rate Limits
Modern Chromium, Firefox, and Safari compositors synchronize `requestAnimationFrame` to the active display's VSync interval (60Hz, 120Hz, 144Hz, 240Hz, 360Hz+). As a result:
- An idle or light test naturally locks to your monitor's active refresh rate.
- Power-saving modes, battery saver settings, or OS display settings set to 60Hz will cap browser FPS accordingly.

### 4. WebGL Stress Test Lab
To evaluate sustained GPU/browser throughput beyond idle refresh limits, the **Stress Test Lab** progressively scales WebGL draw complexity (including an automated ramp mode) while tracking live frame-time graphs, 1% Lows, and stability metrics in real time.

## Live Tools
- **Main FPS Counter & 1% Low Monitor:** https://fps-tester.com
- **Official Contact:** contact@fps-tester.com

## Privacy & Security
All calculations execute locally on the user's device. No telemetry, files, or hardware identifiers are uploaded—verifiable directly through browser DevTools.
