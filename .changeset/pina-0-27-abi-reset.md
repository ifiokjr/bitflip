# Upgrade to Pina 0.27.0 and ABI 0.22

**Breaking:** the migration history restarts at version 0 under ABI 0.22, with no data migration from earlier deployments. The ABI 0.21 records held no publication receipts and are preserved unchanged in `bitflip_program/migrations-archive/abi-0.21/`. Account, instruction and event field layouts are the same as before, and so is the generated Dart client.

- Update `pina`, `pina_test`, both Cargo lockfiles and the `ifiokjr/nixpkgs` pin that provides the Pina CLI.
- Declare a Token-2022 extension policy on every mint and token account load, keeping the previous checks.
- Drop the generated `tests/abi_layout.rs`; Pina now tracks the manifest at compile time.
