# Novum Vexillum MP Compatibility Patch

Version 1.1 fixes only deterministic, semantics-preserving compatibility issues:

- Registers four dynamically used tokens as synchronized tokens to avoid token-order OOS.
- Updates 19 obsolete DLC trigger checks to the HOI4 1.19 syntax in Global Conflict:
  - `has_dlc_aat` → `has_dlc = "Arms Against Tyranny"`
  - `has_dlc_bba` → `has_dlc = "By Blood Alone"`
  - `has_dlc_lar` → `has_dlc = "La Resistance"`
  - `has_dlc_nsb` → `has_dlc = "No Step Back"`

It does not disable content or guess at the intended behavior of malformed focuses,
events, scripted effects, or missing localisation text. Enable this patch after all
Novum Vexillum / Global Conflict mods. Every MP participant must use the same patch.
