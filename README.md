# lastref-ui

Desktop UI for lastref, a read-only Btrfs snapshot space explorer.

lastref-ui opens on why a Btrfs disk is full, then shows how much space you
get back if you delete a selection of snapshots. It reads a scan index
produced by lastref-core, so the scanner can run as root on another machine
(for example over SSH) while the window stays unprivileged.

Built with Rust and [egui/eframe](https://github.com/emilk/egui).

## Scope

- Opening view splits used space into live files, data held by one snapshot,
  data shared between snapshots, and whatever the scan cannot explain.
- Visual snapshot timeline with a live total for the selection.
- Target snapshot layouts: Snapper first, then Timeshift.
- Read-only. It shows the command to delete snapshots instead of running it.
- Linux only: glibc and musl (including Alpine), x86_64 and aarch64.

## Status

Early design stage.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Licensed under either of [MIT](LICENSE-MIT) or
[Apache-2.0](LICENSE-APACHE), at your option.
