# Models Lab — body pool for ARCHIVE (Kaluga 2059)

## models/makehuman/ — the 50-body pool
- 50 rigged bodies: `citizen-001-rigged.glb` + `citizen-002.glb` … `citizen-050.glb`
- `body-pool-manifest.json` — per body: gender, ageBand, ancestry, build, heightM, skinHex. This manifest is the data foundation of the identity system (50 bodies × faces × outfit recipes × palettes × voice seeds = thousands of citizens).
- Made with MakeHuman/MPFB (Blender 4.5), default rig (163 bones), scale in meters. **Output is CC0.**
- Bodies only — no clothes/hair by design: clothing is data applied in-engine (Wardrobe System).
- Composition: 26 M / 23 F / 1 androgynous; heights 1.558–1.949 m; normals-weighted with sprinkle classes (mob enforcers ×2 + boss ×1, bandits ×2, sleuths ×2, nightlife ×2, high-fashion ×3, soldier + black-guard ×2).

## Not in this repo (on purpose)
- zombie.glb + 7 Mixamo FBX clips — already committed in `lottydarko/full-island-engine` under `public/animations/`.
- Mixamo character FBXs (Swat, Brute, Prisoner, Gas Mask, named citizens) — join this repo in a later push.
