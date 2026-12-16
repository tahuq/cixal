# cixal design notes

These design notes explain why cixal keeps its interest map report sorted, small and free of runtime dependencies.

Goal: interest map for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Floating-point arithmetic cannot represent most decimal cents exactly, so this case is handled explicitly.
