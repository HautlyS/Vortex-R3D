# Techno Sutra DEMO

A cross-platform Techno Sutra DEMO built with Bevy (Rust) that renders equirectangular 360° images as immersive first-person experiences.

## Features

- 🌐 **Equirectangular to Cubemap Conversion** - Automatic GPU-ready conversion
- 🎮 **First-Person Controls** - Mouse look + keyboard navigation
- 🎭 **3D Character Integration** - GLB/GLTF model support
- 🔊 **Spatial Audio** - 3D positional audio for characters
- 🖥️ **Cross-Platform** - Desktop (Windows/macOS/Linux) + Web (WASM)

## Quick Start

### Prerequisites

```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Add WASM target (for web builds)
rustup target add wasm32-unknown-unknown

# Install trunk (for web builds)
cargo install --locked trunk
```

### Run Desktop

```bash
cargo run --release
```

### Run Web

```bash
trunk serve
# Open http://localhost:8080
```

## Controls

| Input | Action |
|-------|--------|
| **Click** | Capture mouse |
| **Mouse Move** | Look around |
| **WASD / Arrows** | Look around |
| **+/-** | Adjust FOV |
| **Space** | Toggle character audio |
| **Escape** | Release mouse |

## Project Structure

```
techno-sutra-demo/
├── src/
│   ├── main.rs              # Entry point
│   ├── lib.rs               # GamePlugin + states
│   ├── loading.rs           # Asset loading
│   ├── panorama.rs          # Equirect→Cubemap conversion
│   ├── character.rs         # GLB + spatial audio
│   ├── routes.rs            # Scene routes
│   ├── room_audio.rs        # Room audio
│   ├── energy_particles.rs  # Particle effects
│   ├── portal_transition.rs # Portal transitions
│   ├── vortex_transition.rs # Vortex transitions
│   ├── camera/              # Desktop / VR / WebXR cameras
│   ├── input/               # Desktop / touch / VR / WebXR input
│   ├── platform/            # Desktop / VR / WebXR platform glue
│   ├── core/                # Core types
│   ├── player/              # Player
│   ├── world/               # World / scene
│   ├── glb_character/       # GLB character loading
│   ├── book_reader/         # In-world book reader (animation/content/ui)
│   ├── holographic/         # Holographic effects
│   ├── ibl/                 # Image-based lighting (analysis/light probes)
│   ├── portals/             # Portals
│   ├── post_process/        # Post-processing
│   └── upload_room/         # Upload room (file picker/scene/ui)
├── assets/
│   ├── panoramas/           # demo.jpg, demo2.jpg, demo3.jpg (equirectangular)
│   ├── models/              # modelo1.glb, modelo2.glb, modelo3.glb
│   ├── audio/               # dialogue, modelo1-3, soundtrack1-3
│   ├── shaders/             # WGSL shaders (portal/vortex/post-process)
│   └── icons/
├── Cargo.toml
├── index.html               # WASM template
└── Trunk.toml               # WASM build config
```

## Adding Your Own Panorama

1. Place a 2:1 aspect ratio image (e.g., 4096x2048) in `assets/panoramas/`
2. Update `src/loading.rs` to point to your image:
   ```rust
   #[asset(path = "panoramas/your_panorama.jpg")]
   pub demo_panorama: Handle<Image>,
   ```
3. Run `cargo run`

## License

MIT / Apache-2.0
