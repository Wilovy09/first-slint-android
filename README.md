# Slint on Android - Hello World

> [!NOTE]
> This project need a simple base for slint.

1. Install `slint` with the feature `backend-android-activity-06``
2. We need to create a `lib.rs` on the `src/``

```txt
📂 src/
├── 🦀 lib.rs
└── 🦀 main.rs
```

3. In the `Cargo.toml` we need to add a `[lib]` with `crate-type = ["lib", "cdylib"]`. Like this:

```toml
[package]
name = "first-slint-android"
version = "0.1.0"
edition = "2024"

# This part ⬇️
[lib]
crate-type = ["lib", "cdylib"]

[dependencies]
slint = { version = "1.13.1", features = ["backend-android-activity-06"] }

[build-dependencies]
slint-build = "1.13.1"
```

4. In `lib.rs` we need to add some things.

```rs
slint::include_modules!();

fn ui() -> AppWindow {
    AppWindow::new().unwrap()
}

pub fn main() {
    ui().run().unwrap();
}

#[cfg(target_os = "android")]
#[unsafe(no_mangle)]
fn android_main(app: slint::android::AndroidApp) {
    slint::android::init(app).unwrap();
    ui().run().unwrap();
}
```

5. In `main.rs` add this:

```rs
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

use std::error::Error;

slint::include_modules!();

fn main() -> Result<(), Box<dyn Error>> {
    first_slint_android::main();
    Ok(())
}
```

6. Now pull this docker image

```session
docker pull sergioribera/rust-android:1.80-sdk-36
```