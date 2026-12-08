# Booster T2 (31 dof, no hands)

`t2.urdf`, `t2.xml` and `meshes/` are BoosterRobotics/booster_assets @12a9751 `robots/T2/T2_31dof` (BSD-3-Clause,
`LICENSE.booster_assets`), with collision changed where Booster's leaves the body empty or simplified: a lower-trunk box
and a `waist_roll_link` box over the belly, and a sphere on each `*_shoulder_pitch_link` over the shoulder cap. The
feet collide as Booster's MJCF boxes (0.216 x 0.082 x 0.075 m) in both files; the URDF's foot meshes collided as a
different shape in Newton than in MuJoCo. The pairs the new shapes
overlap at rest are excluded in `t2.xml` and filtered in the T2 asset cfg (`hcrl_isaaclab.assets.t2.T2_FILTERED_PAIRS`).
The URDF carries the head and waist RGB-D camera frames (`head_booster_stereo_rgb_link`,
`waist_booster_stereo_rgb_link`).

Joint ranges are Booster's published ones; they have not yet been checked against the T2's hardware stops.

`t2_revo2.urdf` and `t2_revo2.xml` are the same T2 with Booster's BrainCo Revo2 hands
(booster_assets `robots/T2/T2_31dof_Revo2Hand`, @3c2dfa9): each `*_wrist_roll_link` and everything below it comes
from that variant, every other element from `t2.urdf` / `t2.xml`, so the body, feet and ranges match the no-hand T2.
Each hand has 11 joints; in the URDF 5 of them mimic another (6 actuated), while the MJCF actuates all 11.
`t2_revo2_open.urdf` is `t2_revo2.urdf` with the 22 finger joints fixed at zero (hands open), leaving the T2's 31 joints.

Booster's Revo2 file widens the ankle pitch range to [-0.838, 0.576]; the T2 keeps its own [-0.646, 0.332].
Booster's Revo2 MJCF has wrong inertias on the wrist roll and fingertip links; `t2_revo2.xml` takes them from the URDF.
