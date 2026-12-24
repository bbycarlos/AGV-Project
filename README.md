# AGV-Project

A 6-wheel Automated Guided Vehicle (AGV) chassis and trailing-arm suspension modeled in **Autodesk Fusion 360**, intended to simulate a linear drive at **5 m/s** from a start point to an end point using the Dynamic Event Simulator.

## Project Overview

- **CAD / Simulation Tool:** Autodesk Fusion 360 (Dynamic Event Simulator)
- **Objective:** Model a chassis with a trailing-arm suspension (spring + telescopic damper) and simulate linear motion across a set path.
- **Status:** CAD assembly complete; Dynamic Event Simulation solve failed (investigation pending).

## Design Methodology

The assembly consists of two major component groups repeated across **6 wheels**:

1. **Chassis**
   - `1000 × 650 × 250` solid block with cutouts along the bottom to house the suspension assemblies.
2. **Wheel & Suspension Assembly** (×6)
   - Wheel
   - Hub
   - Trailing arm
   - Spring
   - Piston
   - Piston housing

### Joint Configuration

| Component A | Component B | Joint Type | Notes |
| --- | --- | --- | --- |
| Spring | Chassis | Rigid | Upper mount fixed to chassis body |
| Spring | Piston housing | Rigid | Fixed connection to damper housing |
| Piston | Piston housing | Slider | Telescopic damper travel |
| Trailing arm | Chassis | Revolute | Pivots around chassis mounting point |
| Trailing arm | Hub | Rigid | Fixed connection to wheel hub |
| Piston housing | Hub | Rigid / Fixed at angle | Angled mount (check degree of freedom—see below) |
| Wheel | Hub | Revolute | Rotates around wheel axle |

*This configuration is mirrored/repeated for all 6 wheel assemblies.*

## Simulation Procedure & Results

- **Study Type:** Fusion 360 Dynamic Event Simulation
- **Input Condition:** Linear velocity of **5 m/s** applied to the chassis
- **Result:** The job finished with errors (*"an unknown error occurred"*), producing no results.

## Next Steps / Troubleshooting

A likely cause of the solver error is an **over-constrained kinematic loop** in the suspension joints:
- The spring and piston housing are rigidly attached to the chassis, and the piston housing is also connected to the hub—while the trailing arm pivots on the chassis and joins rigidly to the hub. Because the telescopic damper does not have rotational degrees of freedom at its chassis/hub mounts, the closed loop can lock up or fail to solve.
- **To investigate:**
  - Verify whether replacing rigid mounts on the damper/spring ends with **Revolute** or **Ball** joints allows the suspension to articulate cleanly when dragged in the workspace.
  - Check for unintended initial contact/penetration between the chassis cutouts, wheels, and ground plane.
  - Confirm that the trailing-arm suspension moves smoothly in a single-wheel test before running all 6 wheels.

## Conclusion

The 6-wheel vehicle model was built to proportion and fully assembled in Fusion 360, but the Dynamic Event Simulation failed with an unknown error. Further investigation into joint degrees of freedom, contacts, and solver setup is needed to achieve a successful run.
