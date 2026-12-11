# Four leg frame for MG996R servos

Printable frame for a walker with 4 legs and 12 servos (3 joints per leg). It carries the `servo_control` board of this repository. All dimensions are in millimetres.

<p align="center">
  <img src="../../docs/images/quadruped_iso.png" alt="Four leg frame, isometric view" width="640">
</p>

> Status: printed and assembled with the `servo_control` board and 12 MG996R servos. Print settings and fits are not documented yet.

<p align="center">
  <img src="../../docs/images/build_iso.jpg" alt="Assembled four leg frame" width="640">
</p>

## Parts to print

| File | Quantity | Size | Solid volume | Print orientation |
|---|---|---|---|---|
| `plaque_inferieure_x1.stl` | 1 | 164 x 124 x 4 | 77.7 cm3 | Flat, as exported |
| `plaque_superieure_x1.stl` | 1 | 164 x 124 x 32 | 85.1 cm3 | Flat, board supports pointing up |
| `support_coxa_A_x2.stl` | 2 | 72 x 66.5 x 32 | 28.5 cm3 | Lay the 6 mm servo flange on the bed |
| `support_coxa_B_x2.stl` | 2 | 72 x 66.5 x 32 | 28.5 cm3 | Lay the 6 mm servo flange on the bed |
| `femur_x4.stl` | 4 | 84 x 24 x 6 | 10.3 cm3 | Flat, as exported |
| `tibia_x4.stl` | 4 | 122 x 34 x 6 | 15.2 cm3 | Flat, as exported |

The suffix of each file name is the quantity to print. The largest part needs a 164 x 124 mm bed.

## Hardware

| Item | Quantity | Notes |
|---|---|---|
| MG996R servo | 12 | 4 in the body (coxa), 2 per leg (femur, tibia) |
| Round aluminium servo horn, 25T | 12 | 4 x M3 on a 14 mm circle, mounting face 8.5 mm above the servo case |
| 623ZZ bearing (3 x 10 x 4) | 4 | Lower pivot of each coxa support |
| M3 x 30 standoff | 4 | Between the two plates |
| M3 screws and nuts | | All screw holes are 3.2 mm |
| M3 washer, 1 mm thick | 4 | Between each bearing and the bottom plate, on the inner ring only |
| Cable ties, up to 4.8 mm wide | | Slots are 5.5 x 2.5 mm |

The horn is the least certain dimension of the design. Measure yours before printing the coxa supports and the femurs.

## Assembly notes

### Body

The four coxa servos go through the top plate, shaft up, 60 mm from the body centre along its length and 40 mm across. The bottom plate closes the body on four M3 x 30 standoffs and carries the lower pivot of each leg.

### Coxa supports

- Support A goes on the front left and rear right legs. Support B is its mirror and goes on the front right and rear left legs.
- The arm with the four hole horn pattern is the top one. The arm with the 10 mm bore is the bottom one and takes the 623ZZ bearing.
- The bearing bore is drawn at its nominal 10.0 mm. Adjust it for your printer.

### Legs

Each femur links two horns: the femur servo, fixed in the coxa support, and the tibia servo, fixed in the tibia plate. Femurs and tibias are the same parts on the four legs.

### Board mount

The top plate holds the `servo_control` board (94.6 x 66.7 mm, outline of the current KiCad file, not of the older fabrication files in `pcb/servo_control/plot`).

- The board has no mounting holes. It rests on six supports that touch only 1.5 mm of its edge.
- It sits 23 mm above the plate, long side across the robot, to clear the two 18650 holders underneath.
- One cable tie holds it down. Pass it through the pair of slots that lines up with the component free strip of the board, 39.5 mm from the ESP32 end. A second pair of slots allows the board to be mounted the other way round.

<p align="center">
  <img src="../../docs/images/quadruped_top.png" alt="Top view" width="38%">
  <img src="../../docs/images/quadruped_side.png" alt="Side view" width="60%">
</p>

## Geometry

Values for inverse kinematics and gait code.

| | |
|---|---|
| Coxa axes | 60 mm forward or back and 40 mm left or right of the body centre |
| Leg direction at rest | 45 degrees from the forward axis |
| Coxa link | 44 mm from the coxa axis to the femur axis |
| Femur | 60 mm between axes |
| Tibia | 100 mm from the tibia axis to the foot tip |
| Foot offset | 16 mm sideways from the plane of the leg |
| Rest pose | Femur 20 degrees above horizontal, tibia 15 degrees outward from vertical |
| Stance at rest | 321 x 236 mm between foot tips, 38 mm of ground clearance |

## Joint travel

Checked for collisions in CAD with the board and the batteries in place, measured from the rest pose.

| Joint | Travel |
|---|---|
| Coxa | 45 degrees each way |
| Femur | 60 degrees up, 30 degrees down |
| Tibia | 90 degrees outward, 20 degrees inward |

The servos of mirrored legs turn in opposite directions for the same foot motion.

## Gait check

<p align="center">
  <img src="../../docs/images/quadruped_walk.gif" alt="Trot gait in CAD" width="640">
</p>

A trot gait was run through the joints of the CAD assembly: diagonal legs move together, 50 mm stride, 28 mm foot lift, feet 15 mm further out than in the rest pose. The cycle stays inside the joint travel and no part interferes at the 8 poses checked along it. This is a kinematic check only: the ground, the servo torque and the balance of the robot are not simulated.

## Limitations

- The parts have sharp edges (no fillets) and the screws are not modelled.
- With 4 legs, 6 of the 18 servo outputs of the board stay free.
