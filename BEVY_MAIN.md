# bevy-main

This branch follows Bevy's git `main` branch for the Jackdaw editor, which
builds on Bevy main. It is upstream `main` with the Bevy crates (and the
avian dependency forks) taken from git instead of crates.io, plus the fixes
needed to compile against Bevy main.

parry takes its vector types from `glamx`, whose releases use an older glam
than Bevy main. The workspace patches `glamx` with the `bevy-main` branch of
`https://github.com/jbuehler23/glamx`. A patch applies only at the root of the
workspace being built, so a consumer adds the same `[patch.crates-io]` entry
to its own root manifest.

The `debugdump` examples and their `bevy_mod_debugdump` dev-dependency are
removed, since that crate only has releases for released Bevy.

Bevy comes from `https://github.com/bevyengine/bevy` with `rev` set to one
commit. The dependency forks still ask for its `main` branch, so the root
manifest patches `https://github.com/bevyengine/bevy` with the same commit. Cargo
refuses a patch with the address it replaces, so the patch spells the address
`https://github.com/bevyengine//bevy`. A consumer adds the same patch section to
its own root manifest, with the same `rev`, and gets one copy of Bevy.

## Moving to a newer Bevy commit

1. Rebase this branch on upstream `main`.
2. Change `rev` in the root manifest and in every crate's manifest, then run
   `cargo update -p bevy` and `cargo check -p avian3d -p avian2d` to find what
   broke.
3. Fix the compile errors, commit, and push `bevy-main`.
4. In each consumer, change the `rev` of its patch section to match and run
   `cargo update -p avian3d -p avian2d`.

The dependency forks (`bevy_heavy`, `bevy_transform_interpolation`,
`glam_matrix_extras`, `glamx`) carry the same branch and are moved first, in
that order: `glam_matrix_extras` and `glamx`, then `bevy_heavy` and
`bevy_transform_interpolation`, then `avian`.
