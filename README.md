🎬 Canvas Motion Studio

Open-source, browser-based kinetic motion graphics studio built with HTML5 Canvas and Web Audio API.

Design, customize, preview, and export 60 FPS motion graphics directly in your browser — with zero heavy desktop software, zero installations, and zero server dependencies.

✨ Features

4 Built-In Kinetic Templates

Kinetic Title — Staggered wipe reveal with dynamic accent bar and pill badge

Stat Pulse — Radial progress counter with expanding pulse rings

Lower Third — Split pillar animated broadcast badge

Neon Grid — Retro 3D perspective horizon wave with glowing sun orb

Multi-Aspect Ratio Canvas — Switch seamlessly between 9:16 (Vertical/Reels/Shorts), 16:9 (Landscape/YouTube), and 1:1 (Square) at full HD resolution (1080×1920, 1920×1080, 1080×1080).

Real-Time Customization — Live headline, subtitle, accent color swatches, custom background color, loop duration, and playback speed controls.

Interactive Timeline & Guides — Play/pause (Space), frame scrubber, rule-of-thirds safe zone grid, and deterministic particle overlay.

Procedural Web Audio SFX — Built-in synthesized impact and whoosh sound effects via the Web Audio API (no external audio files required).

One-Click Browser Export

Export crisp full-resolution PNG snapshots

Record and download smooth WebM video loops directly via MediaRecorder

🚀 Live Demo

You can run it directly in any modern browser by enabling GitHub Pages in this repository:

Go to Settings → Pages

Under Source, select main branch and / (root)

Click Save — your live studio will be available at:
https://freakyregion-cyber.github.io/canvas-motion-studio/

🛠️ Local Setup

Because the entire engine is self-contained in a single index.html file, running it locally takes seconds:

git clone https://github.com/freakyregion-cyber/canvas-motion-studio.git
cd canvas-motion-studio
# Open index.html in any modern browser (Chrome, Edge, Firefox)


🗺️ Roadmap

[ ] WebCodecs MP4 Export — Hardware-accelerated .mp4 muxing with audio sync

[ ] Template Marketplace / JSON Presets — Import & share custom motion templates

[ ] Keyframe Editor — Fine-grained easing and layer timing controls

[ ] Batch Rendering API — Automated programmatic rendering for social workflows

📄 License

This project is open-source and available under the MIT License.
