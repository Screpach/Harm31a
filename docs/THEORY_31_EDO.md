# 31-EDO Theory Foundation

## 31 Equal Divisions of the Octave
Harm31a uses 31 equal divisions of the octave as its native pitch grid.

## Frequency Formula
All pitch-to-frequency calculations must use:

`frequency = referenceHz * 2 ** ((absoluteStep31 - referenceStep31) / 31)`

## Natural Step Constants
- `C = 0`
- `D = 5`
- `E = 10`
- `F = 13`
- `G = 18`
- `A = 23`
- `B = 28`

## Accidental Step Constants
- `half-flat = -1`
- `flat = -2`
- `natural = 0`
- `half-sharp = +1`
- `sharp = +2`
- `double-flat = -4`
- `double-sharp = +4`

## Enharmonic Distinction
Enharmonic spellings are distinct objects in the pitch model.
Example: `G#` and `Ab` are not the same object unless an explicit spelling relation is defined.

## Prohibited Internal Authorities
- No 12-EDO pitch-class internal authority.
- No Riemannian internal theory authority.
- No Neo-Riemannian internal theory authority.
