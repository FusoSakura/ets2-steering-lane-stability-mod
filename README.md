# ETS2 Steering & Lane Stability Tweaks

A small Euro Truck Simulator 2 mod that overrides `def/vehicle/physics.sii`
to make manual steering (keyboard/gamepad) less twitchy and easier to hold
a straight line with.

## Changes vs. the base game `physics.sii`

| Parameter | Default | This mod | Why |
|---|---|---|---|
| `max_visual_rotation` | *(commented out, obsolete since 1.58)* | `60` | Enabled again for a larger visual front-wheel turn angle. |
| `steering_sensitivity_multiplier_100kmh` | `0.4` | `0.3` | Gentler relative-steering input at highway speed, less over-correction. |
| `steering_sensitivity_multiplier_minimum` | `0.2` | `0.15` | Keeps the sensitivity curve smooth alongside the change above. |
| `sway_bar_stiffness_factor` | `1.0` | `1.15` | Stiffer front anti-roll bar, less body roll on small corrections. |
| `damping_scaling_front_factor` | `1.0` | `1.1` | More front suspension damping, less bounce feeding back into steering. |

`steering_speed_coef` / `steering_angle_coef` / `steering_ratio_coef` were
deliberately left untouched, since the file's own changelog notes they were
recalibrated in 1.33 to match real trucks' turning circles.

## Install

1. Copy `steering_lane_stability.scs` into your
   `Documents/Euro Truck Simulator 2/mod/` folder.
2. Launch the game, open the in-game **Mod Manager**, and enable
   "Steering & Lane Stability Tweaks".
3. Make sure it's above any other mod that also overrides
   `def/vehicle/physics.sii` in the mod load order.

## Source

`source/` contains the plain-text `.sii` files used to build the archive,
for anyone who wants to inspect or tweak the values further.
