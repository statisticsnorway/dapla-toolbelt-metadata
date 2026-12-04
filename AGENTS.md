# Repository guidance

- Read [CONTRIBUTING.md](CONTRIBUTING.md) for this repository's setup, test commands, and model compatibility process.
- Resolve Metadata System Home from an explicitly set `METADATA_SYSTEM_HOME`;
  when it is unset, use the Home checkout explicitly selected by the harness,
  never infer a parent directory. Read Home's `AGENTS.md` first, then the
  task-triggered guide relative to Home. For Python work, read
  `docs/standards/python.md`.
- If no Home checkout is selected, clone
  `https://github.com/statisticsnorway/metadata-system.git` to a selected
  location and set `METADATA_SYSTEM_HOME` to it. If required guidance is
  missing, report it and select the Home revision containing it before
  dependent work.
- Local domain, security, and organizational rules remain authoritative. For
  ADR work, read local ADR guidance first, then use the canonical
  [ADR format](https://github.com/statisticsnorway/metadata-system/blob/main/docs/adr-format.md).
