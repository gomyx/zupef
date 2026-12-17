# zupef design notes

These design notes explain why zupef keeps its datetime count report sorted, small and free of runtime dependencies.

Covers datetime count for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Integers are 64-bit, so larger values must be strings, so this case is handled explicitly.
