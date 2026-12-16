# vebos design notes

These design notes explain why vebos keeps its date pattern report sorted, small and free of runtime dependencies.

Goal: date pattern for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Number formatting swaps comma and period between locales, so this case is handled explicitly.
