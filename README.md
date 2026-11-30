# fx_sim.entpkg

Zero-asset GPU transient particle and soft-depth volumetric micro-FX package for [Entelechy](https://github.com/Fynn-3D/entelechy).

## Installation

Clone into your local Entelechy package shelf and include it on `ENTELECHY_PACKAGES`:

```sh
git clone https://github.com/entpkg/fx_sim.entpkg
export ENTELECHY_PACKAGES="<path-to-entelechy>/packages:$PWD"
```

Reference it from any `.esn` scene or `.ent` document:

```text
use "fx_sim.entpkg";
```

## Dependencies

Depends only on Entelechy's built-in atom packages (`random.entpkg`, `geometry.entpkg`).

## What It Provides

- **Deterministic GPU Particle Physics (`fx_sim.step@1`)**: 96 recycled particle slots across four physical archetypes with zero atomic contention (bit-consistent across `gpu` and `jit`):
  1. **Desert Sand Dust Plumes (`kind = 1`)**: Billowy multi-octave FBM dust clouds with Henyey-Greenstein Mie forward sun scattering, aerodynamic wind drift, and soft-depth occlusion fade against solid geometry.
  2. **Ballistic Water Splash Spray & Droplets (`kind = 2`)**: Gravity-arcing (`-13.8 m/s²`) velocity-stretched sparkling spray clusters for wading footsteps, combat water rolls, landings, and blade water slashes.
  3. **Ground-Hugging Wind Sand Streamers (`kind = 3`)**: Subtle translucent wind-driven sand wisps drifting over dry desert ground.
  4. **Tossed Sand Grit & Combat Sparks (`kind = 4`)**: Velocity-stretched specular debris streaks.
- **Screen-Space Projection (`fx_sim.project@1`) & Half-Res Soft Volumetric Renderer (`fx_sim.render@1`)**: Pre-projects every particle once and composites at `<= 480×270` (`~0.25 ms/frame` on GPU) into a pre-multiplied `Grid<Vec4 as f16>` buffer blended in 1 tap via `fx_composite`.
- **Drop-In Sub-Graph (`graphs/particles.esn`)**: Single-node drop-in taking `emitter`, `light`, `lens`, and `scene_hdr` (`Grid<Vec4 as f16>` whose `.w` holds linear solid depth).

## Verification

```sh
entelechy package fx_sim.entpkg
entelechy check fx_sim.entpkg/tests/smoke.esn
entelechy replay fx_sim.entpkg/tests/smoke.replay --backend gpu
entelechy replay fx_sim.entpkg/tests/smoke.replay --backend jit
```

## License

MIT — see [LICENSE](LICENSE).
