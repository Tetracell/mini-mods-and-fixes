# neXt-Ray Reflex Lens Fix

Fixes 3D Shader Scopes (3DSS) reflex/red-dot sights when running GAMMA on the **neXt-Ray (DX12)** renderer.

## Symptoms fixed

- **Reflex lens glows / blooms bright.** The lens tint renders at full strength and blows out, mostly noticeable with SSS bloom enabled.
- **Reflex reticles missing or broken.** The red dot doesn't render, or renders wrong, on 3DSS reflex sights.

## What it changes

It overrides five pixel shaders from **3DSS for GAMMA** (`410- 3DSS for GAMMA - Redotix99 & Andtheherois & party50`, version 5.02):

| File | Change |
|---|---|
| `models_reflex_lens.ps` | `current_lum()` now returns 0 when the `$user$tonemap` read is 0. SSS bloom's emissive pass draws HUD objects before `phase_combine` binds the tonemap texture, so the lens used to read 0 luminance and draw its tint at full opacity. |
| `models_reflex_reticle.ps`<br>`models_reflex_reticle_3db.ps`<br>`models_reflex_reticle_simple.ps`<br>`models_reflex_reticle_simple_3db.ps` | The pixel shader input semantics for `T`/`B`/`N` changed from `TEXCOORD3-5` to `TEXCOORD2-4` so they match what the vertex shader outputs. DX11 lets the mismatch slide; DX12 doesn't. |

Nothing else in those shaders changes.

## Install (Mod Organizer 2)

1. Copy the `neXt-Ray Reflex Lens Fix` folder (the one with `gamedata` inside) into your GAMMA `mods` folder. You can also zip it and install it through MO2.
2. Enable it in MO2 and put it **below** `3DSS for GAMMA` (and below anything else that ships `models_reflex_*.ps`) so it wins the conflict.
3. Clear your shader cache before launching.

To uninstall, disable or remove the mod.

## Notes

- This targets the 3DSS for GAMMA 5.02 shaders. If 3DSS updates those files, this fix may overwrite the newer versions. Diff them before you use it.
- It's written for neXt-Ray. Both changes should also be safe on stock DX11, since the semantics now match the vertex shader and the tonemap guard only kicks in on a zero read.

## Credits

The original shaders are from **Parallax Reflex Sights** by LVutner and party_50, as packaged in **3DSS for GAMMA** by Redotix99, Andtheherois and party50 (with Mark Switch support by party50 and meowie). This fix only makes the small changes listed above. All credit for the sights goes to them.
