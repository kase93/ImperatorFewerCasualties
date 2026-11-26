# ImperatorFewerCasualties

Lowers the global strength-damage multipliers so land battles and naval engagements are less
bloody.

**Game:** Imperator: Rome 2.0.5 · **Workshop ID:** `3482918777`

## What it changes

`common/defines/FC_defines.txt` overrides two `NCombat` values:

| Define | Value |
| --- | --- |
| `NCombat.LAND_STRENGTH_DAMAGE_MODIFIER` | `0.1` |
| `NCombat.NAVAL_STRENGTH_DAMAGE_MODIFIER` | `0.25` |

Both the player and the AI are affected, so wars last longer and manpower losses per battle are
smaller.

## Notes

- Conflicts with other mods that override `common/defines`.
- Values apply on load; no new content, so no save-game breakage is expected.

## Installation

Copy the folder into the game's user mod directory and enable it in the Paradox launcher:

```
%USERPROFILE%\Documents\Paradox Interactive\Imperator\mod\<FolderName>\
```

`descriptor.mod` must stay at the root of the folder.

## License

Released under the MIT License (see `LICENSE`). Game assets, vanilla script files and trademarks
remain the property of their respective owners; only the changes made here are MIT.
