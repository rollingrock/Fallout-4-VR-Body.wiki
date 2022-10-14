Welcome to the Fallout-4-VR-Body wiki!

- [Repositioning](#repositioning)
  * [Recommended Settings](#recommended-settings)
  * [Weapon Repositioning](#weapon-repositioning)
    + [Weapon Rotation](#weapon-rotation)
    + [Weapon Position](#weapon-position)
    + [Reset Weapon Position](#reset-weapon-position)
  * [Scope Reticle Repositioning](#scope-reticle-repositioning)
  * [Reticle Position](#reticle-position)
  * [Reticle Reset](#reticle-reset)
- [Scope Zoom Toggling](#scope-zoom-toggling)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# Repositioning

With FRIK 0.0.47 and above, both individual weapons and the scope reticles (if [Better Scopes VR](https://www.nexusmods.com/fallout4/mods/61214) is installed) can be repositioned. Repositioning requires the use of two inputs.

| ini Setting  | Default (int / enum)| Quest 2 | Index | 
|---|---|---|---|
| `RepositionButtonID` | 33 / vr::EVRButtonId::k_EButton_SteamVR_Trigger | Offhand trigger |  |  |  |
| `OffHandActivateButtonID` | 7 / vr::EVRButtonId::k_EButton_A |Offhand X |  |  |  |

## Recommended Settings

* Settings -> VR -> Rotation Type -> None - The analog joystick on the main hand is used for repositioning. This can be restored after repositioning is done.

## Weapon Repositioning

### Weapon Rotation

1. Select weapon
2. Grip with off hand
3. Adjust angle
4. Click `RepositionButtonID` to save.

### Weapon Position

1. Select weapon
2. Grip with off hand
3. Hold `RepositionButtonID` until haptic pulse (default 1 second `HoldDelay`) to enter reposition mode. This will start in `Weapon Reposition Mode`.
  - X translation (e.g., move weapon forward and back down the barrel) - Move off hand away from starting position in 3. Changes will be previewed.
  - Z/Y (up-down relative to world and left-right relative to arm) - Use main hand analog stick.
4. Release `RepositionButtonID` to save for weapon.

### Reset Weapon Position


1. Select weapon
2. Grip with off hand
3. Hold `RepositionButtonID` until haptic pulse (default 1 second `HoldDelay`) to enter reposition mode. This will start in `Weapon Reposition Mode`.
4. Click `OffHandActivateButtonID` to switch to `Reset to Default Mode`. Weapon translation with the offhand and main hand analog movement stick will be disabled. Repeated will cycle between `Weapon Reposition Mode` and `Reset to Default Mode`
5. Release `RepositionButtonID` to delete offset for weapon.

## Scope Reticle Repositioning

Scopes may need to be calibrated so the reticles are true to the impact.

## Reticle Position

1. Select weapon
2. Bring scope close to HMD to enter scope zoom mode. (Default 20 units, BetterScopesVR ini `lookScopeDistanceThreshold`)
3. Bring offhand close to scope (default 15 units `ScopeAdjustDistance`)
4. Hold `RepositionButtonID` until haptic pulse (default 1 second `HoldDelay`) to enter reposition mode.
5. Use main hand analog stick to adjust reticle.
6. Release `RepositionButtonID` to save.

## Reticle Reset
1. Select weapon
2. Bring scope close to HMD to enter scope zoom mode. (Default 20 units, BetterScopesVR ini `lookScopeDistanceThreshold`)
3. Bring offhand close to scope (default 15 units `ScopeAdjustDistance`)
4. Hold `RepositionButtonID` until haptic pulse (default 1 second `HoldDelay`) to enter reposition mode.
5. Click `OffHandActivateButtonID` to reset to default. You should see the reticle return to the default position.
6. Release `RepositionButtonID` to save.

# Scope Zoom Toggling

Scope zooms can be adjusted from lower magnitudes up to the scope's maximum defined zoom. The steps are defined in Better Scopes VR's ini `ZoomValues`. The defaults are `2.5,4.0,8.0`.

1. Select weapon
2. Bring scope close to HMD to enter scope zoom mode. (Default 20 units, BetterScopesVR ini `lookScopeDistanceThreshold`)
3. Bring offhand close to scope (default 15 units `ScopeAdjustDistance`)
4. Click `OffHandActivateButtonID` to cycle through available scope zooms. You should see the zoom change. The setting is saved automatically.
