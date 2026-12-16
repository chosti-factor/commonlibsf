# CommonLibSF findings to contribute upstream

This branch (`notes`) only holds notes. It is never merged. Each finding becomes its own pull request to
[libxse/commonlibsf](https://github.com/libxse/commonlibsf), on its own branch made from upstream `main`
(for example `fix/processlists-offsets-v2`).

Found while writing Starfield SFSE plugins against Starfield.exe 1.16.244, with the Address Library IDs named below.
Before opening a pull request: check the current upstream still has the issue, and check the game's code again.

Each entry: what's wrong or missing, how it was found, the date, and whether upstream still had it then.
When a finding is sent, move it to "Sent upstream" and keep its row there up to date (open, merged, closed), so this file
always shows where each pull request stands. `gh pr list --repo libxse/commonlibsf --author chosti-factor --state all` lists them.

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

### Actor: virtual function slots near IsInCombat are one off (CCC SF 0.8.2, 2026-11; upstream still had it 2026-12-16)
IsInCombat is slot 0x16B (+0xB58) in 1.16.244, not 0x16C: the Papyrus natives Actor.IsInCombat (RVA 0x1F1F690) and
Actor.GetCombatState (0x1FC6DE0) both call [vtable+0xB58]. GetCombatGroup is likewise one slot early (+0xAF8, slot 0x15F,
not 0x160). Other Actor virtuals near there are suspect too. CCC SF calls the slot directly.

### Functions that aren't in CommonLibSF yet (found for CCC SF and Planets, not Balls; none in upstream 2026-12-16)
Each could be a small "add" pull request (an ID in IDs.h and a wrapper). Address Library IDs for 1.16.244:
- PlayerCamera: set field of view 113443 (writes PlayerCamera +0x280 and the render frustum); the field of view itself
  at PlayerCamera +0x280; the dialogue camera's start 113405 (called from 102807 +0xCB4) and end 113406 (from 102808 +0xA5).
- Actor faces: ChangeAnimFaceArchetype 100510.
- Perks: the perk-rank lookup behind HasPerk, 101224.
- Looking: NPCs' eye targets 81954 (separate from where the head turns); the look routine 100797; the player's look-at point 102782.
- Audio listener: 82754 calls 82753 with the NiCamera node (rows +0x80 front, +0x90 up, +0xA0 side, position +0xB0).
- 3D rebuild: PlayerCharacter::Set3DUpdateFlag, vtable slot 0x96, ID 100721 (ORs flags into [[player+0x228]+8]+0x582).
- Camera fade: the game fades out actors near its dialogue camera, 73306 (+0x339, +0x754).
- Navmesh: none of its functions are mapped (looked for in CCC SF before 1.0; no IDs found by us either).

## To check before it counts

### USER_EVENT_FLAG::POVSwitch (1 << 5) is marked "Unconfirmed"
CCC SF reads it to tell when the game has turned off changing view. Its log shows the flags; checking them in a scene that
locks first person (the CF01 brig) would confirm it.

### Render camera frustum
CCC SF's 0.3.28 dumps found the render camera's frustum (tangents of the half angles) at NiCamera +0x1C0, which looked
different from the library's layout. Not used since; compare with upstream's NiCamera before claiming it.

### SFSE::Init's logger flushes on every line at the log level (src/SFSE/API.cpp)
With logLevel Info, every Info line is written to disk from whichever thread logged it; CCC SF 0.9.39 measured main-thread
stalls of 20-29 ms now and then, and flushes every 3 s instead (warnings and errors at once). Maybe a suggestion (flush
on warn, flush every few seconds), not a bug.


### TESObjectREFR::IsInSpace: what the argument means
Seen: world space type 1, or 5 when passed true. Not confirmed.

## Sent upstream

| Finding | Issue | Pull request | Branch on the fork | Status |
|---|---|---|---|---|
| ProcessLists: members from `numberHighActors` on sit 8 bytes later in 1.16.244 (highActorHandles at +0x60, not +0x58; found in CCC SF, confirmed by another modder) | [#57](https://github.com/libxse/commonlibsf/issues/57) | [#59](https://github.com/libxse/commonlibsf/pull/59), opened 2026-11-25 | fix/processlists-offsets-v2 | **Merged 2026-12-03 (UTC)** |
| (same; first try) | | [#58](https://github.com/libxse/commonlibsf/pull/58) | fix/processlists-offsets | Closed by mistake: a commit amended in a shallow clone lost its parent. Amend only in a full-depth clone |

After a merge: update the projects' CommonLibSF submodule, then drop their workarounds (CCC SF reads ProcessLists +0x60 directly; it
can use the header's highActorHandles again).
