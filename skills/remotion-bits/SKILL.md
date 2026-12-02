---
name: remotion-bits
description: Reference for locating a Remotion Bits component or example explicitly requested for the current project.
---

# Remotion Bits

Consult this reference when the task calls for Remotion Bits. Search terms, selected components, and any adaptation come from the current project.

## Search and retrieve

- MCP exposes `find_remotion_bits` for search and `fetch_remotion_bit` for fetching a specific result.
- The CLI exposes `npx remotion-bits find "<query>" --json` and `npx remotion-bits fetch "<id>" --json`.
- The upstream source lists examples in `docs/src/bits/catalog.ts` and `docs/src/bits/examples/`.

## MCP setup

The stdio server command is `npx -y remotion-bits mcp`.

## References

- [Components](references/components.md)
- [Utilities](references/utilities.md)
- [Patterns](references/patterns.md)
