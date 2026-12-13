# oxideav-gltf

[![CI](https://github.com/OxideAV/oxideav-gltf/actions/workflows/ci.yml/badge.svg)](https://github.com/OxideAV/oxideav-gltf/actions/workflows/ci.yml) [![crates.io](https://img.shields.io/crates/v/oxideav-gltf.svg)](https://crates.io/crates/oxideav-gltf) [![docs.rs](https://docs.rs/oxideav-gltf/badge.svg)](https://docs.rs/oxideav-gltf) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Pure-Rust **glTF 2.0** codec (Khronos KHR-public spec, royalty-free) —
decodes and encodes both the `.gltf` JSON variant and the `.glb` binary
container. Implements the [`oxideav-mesh3d`](https://github.com/OxideAV/oxideav-mesh3d)
`Mesh3DDecoder` + `Mesh3DEncoder` traits.

Part of the [oxideav](https://github.com/OxideAV/oxideav-workspace)
framework but usable standalone.

[Engineering notes](ENGINEERING.md) cover geometry and animation coverage, validation, Draco decoding and the extension roadmap.

The basic workflow reads or writes a `Scene3D`. Check the [extension roadmap](ENGINEERING.md) before relying on an extension to survive a round trip. Draco-compressed mesh data has its own [decoder](ENGINEERING.md#draco-mesh-decoder).

## Installation

```toml
[dependencies]
oxideav-mesh3d = "0.0.7"
oxideav-gltf   = "0.0.5"
```

For a free-standing build that drops the `oxideav-core` dep tree:

```toml
[dependencies]
oxideav-mesh3d = { version = "0.0.7", default-features = false }
oxideav-gltf = { version = "0.0.5", default-features = false }
```

## Reading a glTF file

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    use oxideav_gltf::GltfDecoder;
    use oxideav_mesh3d::Mesh3DDecoder;

    let bytes = std::fs::read("scene.glb")?;
    let mut decoder = GltfDecoder::new();
    let scene = decoder.decode(&bytes)?;

    println!("{} meshes, {} primitives, {} vertices",
        scene.meshes.len(),
        scene.meshes.iter().map(|m| m.primitives.len()).sum::<usize>(),
        scene.vertex_count(),
    );
    Ok(())
}
```

The first four bytes (`b"glTF"`) trigger the binary container parse;
anything else is treated as JSON.

## Writing a `.glb`

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    use oxideav_gltf::GltfEncoder;
    use oxideav_mesh3d::{Mesh3DEncoder, Scene3D};

    let scene = Scene3D::new();
    let mut enc = GltfEncoder::new(); // .glb by default
    let bytes = enc.encode(&scene)?;
    std::fs::write("out.glb", bytes)?;
    Ok(())
}
```

For a `.gltf` JSON file with the binary buffer inlined as a base64
`data:` URI:

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    use oxideav_gltf::{GltfEncoder, OutputFlavour};
    use oxideav_mesh3d::{Mesh3DEncoder, Scene3D};

    let scene = Scene3D::new();
    let mut enc = GltfEncoder::with_output(OutputFlavour::JsonEmbedded);
    let bytes = enc.encode(&scene)?;
    std::fs::write("out.gltf", bytes)?;
    Ok(())
}
```

## Framework registration

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    use oxideav_mesh3d::Mesh3DRegistry;

    let mut registry = Mesh3DRegistry::new();
    oxideav_gltf::register(&mut registry);

    assert!(registry.decoder_for_extension("gltf").is_some());
    assert!(registry.decoder_for_extension("glb").is_some());
    Ok(())
}
```

## License

[MIT](LICENSE)
