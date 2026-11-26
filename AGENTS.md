# AGENTS.md — tv-speaker-grille

Parametric OpenSCAD sound channels (a mirrored pair) for the bottom-firing speakers in Jordan's Amazon Fire TV: each channel seals over one underside speaker grille, turns the sound 90°, and sends it out the front. Source: `tv_speaker_channel.scad`.

## Shared context

Read the shared agent context first: `soul.md` and `memory.md` (especially §8) in the [agents repo](https://github.com/nuniesmith/agents).

## Standing state

- **Both channels are printed** (2026-11-17); the fit test is Jordan's and still pending. Don't redesign before his verdict.
- Jordan's measurements are authoritative: screw holes **0.75" apart centre-to-centre**, **1.5"** from the grille to the pair's centre, grille **3.5" × 1.75"**, screws **1/8"**.
- Fit-test assumptions awaiting the verdict: (1) the hole pair sits outboard of the grille; (2) the 1.5" is to the pair's centre; (3) the 0.75" spacing runs front-to-back. If the fit fails, check these three first.
- Slicing trap: the shared table-fan PrusaSlicer profile is a commented config dump — loading it as-is silently falls back to defaults with no bed heat. De-comment and dedupe first (correct: 205 °C / bed 60 °C first layer, then 200/60, 0.2 mm, 4 perimeters, 25% gyroid).
- Nothing prints without Jordan's word for that print (standing rule, 2026-11-17).
