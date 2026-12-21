# Printabot CNC Robotic Base

I designed this first prototype to test a desktop CNC mill on a practical project. The challenge was to machine a compact chassis that fits four independently driven Mecanum wheels, with 3D-printed TPU mounts holding the servos inside.

**Project status** — This is the starting point for the mechanical design. I'll build on this version to integrate the control electronics, batteries and sensors, then test the drive system and add new features.

<p align="center">
  <img src="docs/base.png" width="540" alt="Assembled robotic base in Fusion, showing the removable top plate and Mecanum wheels">
</p>

## Inside the chassis

Four screws secure the top plate. Underneath it, a blue spacer sits on the chassis walls. The exploded view shows how the bearing and coupling on each side line up with the wheel and servo. Fasteners are hidden for clarity.

<p align="center">
  <img src="docs/exploded.png" width="780" alt="Exploded view with the top plate and spacer above the chassis, the bottom plate below it and the wheels pulled out to either side">
</p>

With the top plate and spacer removed, you can see how the four servo mounts fit between the side walls. This layout will guide the next design changes as I make room for the electronics, batteries and wiring.

<p align="center">
  <img src="docs/interior.png" width="680" alt="Open chassis showing the four blue servo mounts and the space between them">
</p>

## How the Mecanum drive works

Each **ST3215 serial bus servo** drives one **60 mm Mecanum wheel** through a coupling. The serial bus lets a controller address each servo individually, so each wheel can turn at a different speed and in either direction.

<p align="center">
  <img src="docs/drive.png" width="680" alt="One drive assembly with the servo mount, bearing, coupling and angled wheel rollers separated along the axle">
</p>

The rollers sit at 45° to the wheel axle. As a wheel turns, the rollers let it exert force both along the chassis and sideways. The wheels come in mirrored pairs, so those forces can add up or cancel out.

| Motion | Wheel directions |
| --- | --- |
| Drive forward | All four wheels roll forward. The sideways forces cancel out. |
| Slide sideways | One diagonal pair rolls forward and the other rolls backward. The sideways forces add up. |
| Turn in place | The wheels on one side roll forward while the wheels on the other side roll backward. |

For example, the base can slide up to the edge of a workbench while keeping its front pointed in the same direction.

## CAD files

- [Complete assembly · STEP v30](CAD/Robotic_base_CNC_v30.step) — Open this file in Fusion or another CAD application to inspect the assembly and take measurements.
- [Revised TPU servo mounts · Fusion F3D](CAD/Servo_holders_for_TPU_printing_5-40.f3d) — The nut pockets measure 5.40 mm across the flats. Print one mount first and check that the nuts press in without spinning before printing the other three.

<p align="center">
  <img src="docs/soportes.png" width="380" alt="Revised TPU servo mounts with hexagonal nut pockets">
</p>

The assembled view at the top comes from a later Fusion revision. The exploded, interior and drive views were rendered in Blender from the v30 CAD model. The STEP file still contains the original mounts.
