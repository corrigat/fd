curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
cargo fmt -- --check
cargo clippy --all-targets --all-features -- -Dwarnings
cargo test --locked --all-features
rustup toolchain install stable --profile minimal
make
./target/release/fd
