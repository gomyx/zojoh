# zojoh design notes

These design notes explain why zojoh keeps its alpha report report sorted, small and free of runtime dependencies.

Covers alpha report for color values. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- WCAG contrast uses relative luminance, not perceived lightness, so this case is handled explicitly.
