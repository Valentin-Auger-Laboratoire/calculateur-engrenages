# Gear train calculator

**Try the tool:** https://valentin-auger-laboratoire.github.io/portfolio/outils/engrenages/

## What the tool does
A web tool for spur gear train calculations, in plain HTML / CSS / JavaScript (gears drawn and animated in SVG, no library).

**Simple train (several stages)**
- overall and per-stage reduction ratio, output **direction of rotation**;
- output speed and **torque** (with an efficiency per stage);
- **centre distances** and pitch diameters from the module;
- animation of the gears at the right ratio (gears on the same shaft turn together);
- warnings: fewer than 17 teeth (undercut during cutting), too large a ratio on a single stage.

**Epicyclic (planetary) train**
- choice of the fixed member (ring, sun or carrier) and of the input;
- ratio from the **Willis equation**, output direction, planet speed;
- check of the **coaxiality, assembly and neighbouring conditions**;
- animation of the sun, the planets, the ring and the carrier.

## Formulas
| Quantity | Formula |
|---|---|
| Ratio of one stage | ω driven / ω driving = Z driving / Z driven |
| Direction | reversed at each external mesh |
| Centre distance | a = m·(Z1 + Z2) / 2 |
| Willis | (ωs − ωc) / (ωr − ωc) = − Zr / Zs |
| Coaxiality | Zr = Zs + 2·Zp |
| Assembly | (Zs + Zr) divisible by the number of planets |
| Neighbouring | (Zs + Zp)·sin(π / n) > Zp + 2 |

(s = sun, p = planet, r = ring, c = carrier, Z = number of teeth, m = module, n = number of planets.)

## Files
| File | Purpose |
|---|---|
| `engrenages.js` | Calculation engine (testable with Node) |
| `index.html` | User interface, French / English |
| `tests/test.js` | Tests: simple trains, classic epicyclic cases, Willis equation on 2,000 random cases, assembly conditions |

```bash
node tests/test.js
```

## Limitations
Spur gears without profile shift; no tooth strength calculation (bending, contact pressure); the same efficiency is assumed for every stage.
