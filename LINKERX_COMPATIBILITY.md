# LinkerX numeric-key compatibility fork

Base: upstream `serde-rs/json` tag `v1.0.154`.
Branch: `1.0.154-allow-numeric-keys`.

The existing LinkerX patch permits unquoted numeric object keys when the target
map key type accepts numbers. This is required by RocketMQ brokerAddrs maps.
Quoted keys still use upstream MapKey deserialization; string-keyed maps do
not silently coerce unquoted integers to strings. Serialization retains the
standard quoted-key representation.

The fork keeps Rust 1.71 and the upstream feature set. Regression tests cover
signed integer bounds, mixed quoted and unquoted keys, string/slice/reader
inputs, invalid key types and trailing commas. Run the default test suite and
the optional-feature combinations before pushing.

Validation on Rust 1.100:

- Default suite: 242 passed, no failures, one upstream nightly-only UI test ignored.
- All features: 268 passed, no failures, the same nightly-only test ignored.
- no_std library check with alloc,preserve_order passes.
- All-target/all-feature Clippy, formatting and whitespace checks pass.
