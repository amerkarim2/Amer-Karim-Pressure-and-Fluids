# Amer Karim - Pressure and Fluids Calculator

The Thanawiya fluids chapter as a working page: hydrostatic pressure (gauge and absolute), Archimedes
upthrust and apparent weight, the continuity equation, Bernoulli's equation and density. Every number
on the page comes from `lib.js`, the file the test suite runs. `g` is 9.8 throughout.

Built by **Amer Karim**.

- Live page: https://amerkarim114-hab.github.io/Amer-Karim-Fluids-Calculator/
- Source: https://github.com/amerkarim114-hab/Amer-Karim-Fluids-Calculator

## The formulas

```
p = ρ g h            p absolute = p0 + ρ g h        (p0 = 101325 Pa by default)
upthrust = ρ g V      apparent weight = m g − upthrust
A1 v1 = A2 v2
p1 + ½ρv1² + ρg h1 = p2 + ½ρv2² + ρg h2
ρ = m / V
```

## Worked examples the tests assert

- **Water at 2 m depth:** gauge **19,600 Pa**, absolute **120,925 Pa** (with the standard atmosphere
  added), and zero gauge pressure at the surface.
- **Sea water (1030 kg/m³) at 10 m** with g = 9.81 and p0 = 100,000: gauge 101,043 Pa, absolute
  201,043 Pa.
- **Upthrust on 2 litres of water:** **19.6 N**.
- **2 kg body of 1 litre volume under water:** weight 19.6 N, upthrust 9.8 N, apparent weight
  **9.8 N**, sinks.
- **0.5 kg body of 1 litre volume:** the upthrust exceeds the weight by 4.9 N, so it **floats**.
- **Continuity:** 0.01 m² at 2 m/s into 0.005 m² gives **4 m/s** and a flow rate of 0.02 m³/s.
- **Bernoulli:** 200,000 Pa at 1 m/s becoming 3 m/s at the same height gives **196,000 Pa**, a drop of
  4,000 Pa; five metres up costs 49,000 Pa; five metres down gains the same.
- **Density:** 2 kg in a litre is **2000 kg/m³**.

## What the tests also check

- 300 seeded cases where the total head p/(ρg) + v²/(2g) + h is the same at both ends of the pipe,
  which is what Bernoulli's equation says.
- Refusals with a reason: a density of zero or less, a negative depth, a non-number, a zero area or
  volume in continuity and upthrust, and a zero volume in density.

This repo needed no bug fix in the library: the suite passed against the shipped code.

## Tests

```bash
npm test          # node --test, 11 groups
```

## Layout

```
index.html   the page: five panels, one per law
lib.js       the library (browser global FluidCore, or require in Node)
test/        node:test suite against lib.js
```

## Limits

- Static and ideal fluids: no viscosity, no turbulence, no pipe friction.
- Bernoulli is applied along a streamline of an incompressible fluid.
- Apparent weight assumes the body is fully submerged; partial flotation is reported as "floats" only.

## License

MIT, Copyright (c) 2026 Amer Karim. See [LICENSE](LICENSE).