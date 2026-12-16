# CommonLibSF findings to contribute upstream

This branch (`notes`) only holds notes. It is never merged. Each finding becomes its own pull request to
[libxse/commonlibsf](https://github.com/libxse/commonlibsf), on its own branch made from upstream `main`
(for example `fix/processlists-offsets-v2`).

Found while writing Starfield SFSE plugins against Starfield.exe 1.16.244, with the Address Library IDs named below.
Before opening a pull request: check the current upstream still has the issue, and check the game's code again.

Each entry: what's wrong or missing, how it was found, the date, and whether upstream still had it then.

## Open

### TESDataHandler::formArrays reads empty in 1.16.244
The offset is wrong for this version: lookups through it return 0 atmospheres and 0 photo mode features.
Workaround used: look records up by form ID (00000001-007FFFFF, then each master's range).

### BGSPhotoModeFeature (PMFT): the image space pointer isn't at +0x50

### ImageSpaceModifierInstance: Trigger and Stop
IDs 62480 / 62482, crossfade 62485 / 62487, their signatures, and the instance layout: strength +0x10,
flags +0x30 (0x200 = keep). Confirmed in game.

### BGSAtmosphere: the AtmosphereSettings / ScatteringSettings layout
Read from the record's own reflection data (RDIF) and checked in memory:
- AtmosphereSettings at form +0x38: pParent +0x00, ScatteringSettings +0x08.
- ScatteringSettings: Height +0x00 (a UInt32 in metres, 120000 or 80000; **not a float**: writing it as one corrupted two
  atmospheres), UseCustomCoefficients +0x04, Rayleigh +0x08 (molecules per volume, refractive index, depolarization, ozone,
  RayleighCoef), Mie +0x38 (AerosolDensity, AerosolAbsorbtion, MieCoef XMFLOAT4), AerosolPhaseFunction +0x50,
  ScatteringScale +0x54, EdgeEffectExponent +0x58, EdgeEffectCoefficient +0x5C.
- Form type: ATMO 173.

### TESImageSpace: CinematicSettings (2026-12-12; upstream still had the old layout)
From the game's field registration (127487), the constructor (127280) and the loader (62546):
- ColorGradingTexture at +0x58 is a BSFixedString, not a BSFixedString*.
- A bool UseOutdoorLUT at +0x54 is missing.
- Two floats at +0x64 and +0x68 are missing (the largest tint and fade strengths while blending).
- So the part is 0x70 long, and ImageSpaceSettings' pad[8] at +0x218 belongs to it.

### Sky (2026-12-12; upstream still had the old layout)
From the constructor (69266) and the destructor (69271):
- imageSpaceSettings1 at +0x280 is the first of two 0x440-byte blocks (settings 0x3C8, then the colour table mix), up to +0xB00.
- A third ImageSpaceSettings at +0xB08.
- The mix at +0x1558 (float[4], then texture pointer[4]).
- The whole object is 0x1590 bytes.
- GetSingleton is missing: pointer ID 938081.

## To check before it counts

### TESObjectREFR::IsInSpace: what the argument means
Seen: world space type 1, or 5 when passed true. Not confirmed.

## Sent upstream

| Finding | Pull request | Status |
|---|---|---|
| ProcessLists: members from `numberHighActors` on sit 8 bytes later in 1.16.244 (issue [#57](https://github.com/libxse/commonlibsf/issues/57)) | [#59](https://github.com/libxse/commonlibsf/pull/59), branch `fix/processlists-offsets-v2` | Merged 2026-12-02 |
