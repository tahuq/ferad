# ferad design notes

These design notes explain why ferad keeps its unicode audit report sorted, small and free of runtime dependencies.

Goal: unicode audit for INI and config files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Repeated keys either override, append or raise, depending on the library, so this case is handled explicitly.
