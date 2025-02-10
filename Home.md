Welcome to the rsmc wiki!

## Implementation notes

### Terrain generation ([#53](https://github.com/CuddlyBunion341/rsmc/pull/53))


1. Step (terrain shaping)
- 3D fractal perlin noise with low frequency, squash factor to determine terrain density at xyz.
- 2D fractal perlin noise with higher frequency serving as a base layer. Use splines for ridged height map.
- Subtract 3D fractal perlin noise to get cave generation.
- Use strongly flattened 3D noise perlin or worley noise for different rock layers.
- Place stone (base)

2. Step (Decorating)
- Place grass on blocks where there is air above
- Use white noise to place some ores, grow them randomly?

