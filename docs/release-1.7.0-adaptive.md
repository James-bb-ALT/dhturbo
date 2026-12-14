Forge 1.20.1 adaptive fork of [PR #8](https://github.com/Pocky-l/dhturbo/pull/8), based on upstream 1.6.5.

- Pick a biome at the exposed island or cavern floor. End noise settings and end stone select vertical profiles even with skylight. The terrain accuracy check still decides whether Turbo may generate the dimension.
- Reuse neighbouring biome samples across decoration steps and chunks. Sample multiple heights for modded profiles and replay eligible canopy features with their original sorted indices. Virtual levels handle chunk checks and discard scheduled ticks.
- In DH 3.4, prevent cave culling from extending an opaque span across a gap of at least 32 blocks. This targets walls under floating islands without changing world blocks or global vertical quality.
- Custom generators such as Twilight Forest continue to use Distant Horizons. OpenCL terrain generation remains inactive. Replace the previous Turbo jar with this one.

Validation uses the Forge GameTest server with seed 20261009 for terrain fixtures. The profile benchmark generates 16 tiles per dimension, each with 64 x 64 columns. Visual validation in the modpack is pending.

All 33 required Forge GameTests passed. The End fixture kept open space under all 4,062 island columns. The decoration test reported 34 block types and zero failed features. The final run averaged 1,687 ms per End tile and 2,682 ms per Nether tile with the modpack running. Prior 1.6.6-adaptive runs without that competing workload averaged 555–635 and 706–818 ms respectively. These timings do not establish performance parity.

The DH 3.4.1 packed-point check preserved the synthetic island base at Y 215 when cave culling requested Y 52. This check exercised the guard and DH data functions separately from client mixin application.
