# Load Cell Filament Spool Holder

A 3D-printed filament spool holder with an integrated load cell for measuring remaining filament weight. Designed to sit on top of an IKEA LACK Ender 3 enclosure and connected to OctoPrint for live weight monitoring before and during prints.

<img src="images/picture_of_complete_asm.jpg" alt="Completed Spool Holder Assembly" width="200">

<img src="images/spool_holder.jpg" alt="Spool Holder in Use" width="300">

<img src="images/octopi_filament_measurement.png" alt="OctoPrint Interface Showing Measured Weight" width="300">


## Problem Statement

Running out of filament mid-print is frustrating, and not knowing whether a nearly empty spool has enough filament to complete the next job wastes time and material. Existing solutions use strain gauges mounted to the printer frame to weigh the spool, but these hang off the Ender 3 frame and do not fit within an enclosure. This project designs and builds a standalone, 3D-printed spool holder with an integrated load cell to measure remaining filament weight, compatible with an enclosed Ender 3 setup by sitting on top of the enclosure. In this case, an [IKEA LACK table enclosure](https://www.instructables.com/Ender-3-V3-SE-Enclosure/).

## Design Overview

### Objectives
1. Center all spool weight directly over the sensing end of the load cell for accurate measurement. The [load cell selected](https://www.amazon.com/dp/B07Y9QMMNL) was chosen based on similar community projects.
2. Manufacture entirely through 3D printing with minimal hardware assembly.
3. Provide smooth, low-friction spool rotation using bearings. 608 skateboard bearings were selected for their availability and low cost.
4. Enable self-centering across different spool widths using V-groove bearing surfaces.

### Architecture

The spool sits on V-groove wheels that self-center it while keeping all weight over the load cell's sensing end. The V-groove outer rings are press fit onto 608 skateboard bearings and housed in a wheel base assembly. The wheel base mates to a top mounting bracket using cantilever snap fits, providing modularity so the wheel base can be modified or reprinted independently. The top mounting bracket bolts to the load cell, which in turn bolts to a base mount. The base provides a stable platform for the entire assembly and includes an enclosure for the HX711 amplifier board. The HX711 connects to a Raspberry Pi running [OctoPi](https://octoprint.org/) with the [Filament Scale Enhanced](https://github.com/Techman83/Filament-Scale-Enhanced) plugin for live weight display in the OctoPrint web interface.

<img src="images/picture_of_complete_asm.jpg" alt="Complete Assembly" width="500">

<img src="images/assembled_iso_view.jpg" alt="Assembled Isometric View" width="500">

<img src="images/close_up_front_working.jpg" alt="Close Up Front - Working" width="500">

<img src="images/rear_iso_assembled.jpg" alt="Rear Isometric - Assembled" width="500">

<img src="images/pcb_uncovered.jpg" alt="PCB Uncovered" width="500">

<img src="images/spool_holder.jpg" alt="Spool Holder" width="500">

## Critical Parameters

<img src="images/skeleton_model.png" alt="Skeleton Model" width="500">

The width parameter (64mm) was determined by measuring existing filament spools. The wheel separation distance (125mm) was a balance between providing stable contact points to prevent the spool from tipping and keeping it small enough to avoid the spool dropping below the wheels and interfering with the rest of the assembly in the z-direction (and of course needs to be less than the diameter of the spool). 125mm was chosen based on rough measurements of existing spools. These two parameters, along with the geometry of the load cell (sourced as a third-party CAD model), drove the rest of the design geometry.

## Cantilever Snap Fit Design

The cantilever snap fits were designed using this reference: [Plastic Snap Fit Design Guide](Plastic_Snap_fit_design_guide.pdf). The 2A cross-section geometry (rectangular, tapered to half height) from the table below was selected. This geometry provides a good balance between simplicity and allowable deflection, and has been used successfully in past projects.

From the guide, the relevant variables are:

- $y$ - permissible deflection
- $\epsilon$ - permissible strain
- $l$ - length
- $h$ - height
- $b$ - depth

<img src="images/cantilever_table.png" alt="Cantilever Design Table" width="500">

Given the design constraints, $h$ needed to be determined. Rearranging the equation gives:

$h = 1.09 \cdot \epsilon \cdot l^2 / y$

Typical yield strain for PLA is approximately 2%. A value of 1% was chosen to provide a safety margin against yielding, especially given that 3D-printed parts are generally weaker than bulk material due to their layered structure. Care was taken to orient the print so that layers are not stacked along the $l$ direction, which would reduce the yield strain due to the layer interfaces.

The desired deflection was determined by the need to retain the wheel base without over-extending the edge. This gave a reasonable range of 1-3mm; 2mm was chosen as a simple middle ground.

$l$ is driven entirely by the geometry of the wheel base.

These parameters and the equation were entered into Alibre's equation editor to compute $h$ directly from the model dimensions. This approach ensures that if any driving dimension changes, the snap fit geometry updates automatically.

<img src="images/cantilever_snap_sketch.png" alt="Cantilever Snap Sketch" width="500">

<img src="images/cantilever_snap_l_driving_sketch.png" alt="Cantilever Snap - Driving Sketch" width="500">

The snap fit printed and functioned as intended.

Note: The as-printed geometry has a slight rise at the base of the cantilever snap, which would change the effective $l$ and $h$ values. However, this did not affect the design outcome and was accepted as-is.

## PCB Enclosure Cover Design

The objective was to design an easy-to-assemble and easy-to-print cover for the HX711 PCB. A compliant spring cover was chosen, which functions as a curved cantilever beam. Curved beam equations were briefly considered, but since the cover's primary function is aesthetic and protective rather than structural, precise deflection and strength calculations were not warranted. Instead, the geometry was laid out with loose tolerances and a relatively thin wall thickness (1.5mm) to allow sufficient elastic deflection. Experience has shown that thin PLA surfaces can easily deflect large distances without yielding. Additionally, the part is quick to print, making iterative physical testing more practical than detailed analytical modeling.

The first printed version assembled well enough to be functional. A thinner cross-section could reduce the required deflection force for easier assembly.

<img src="images/pcb_cover_design_sketch.png" alt="PCB Cover Design Sketch" width="500">

## Design for Manufacturing and Assembly Notes

Additional design features not covered in the sections above, showcasing consideration for manufacturing and assembly:

**Cable pass-through holes** -- Routed openings for the load cell wiring to pass cleanly between the base and the PCB enclosure.

<img src="images/cable_pass_through_holes_1.png" alt="Cable Pass Through Holes" width="500">

<img src="images/cable_pass_through_holes_2.png" alt="Cable Pass Through Holes" width="500">

**Overhang angles to minimize support material** -- Internal geometry angled to stay within self-supporting overhang limits, reducing print time and post-processing.

<img src="images/angles_prevent_support_material.png" alt="Angles to Prevent Support Material" width="500">

**Lofted hexagonal PCB mounting pins** -- Hexagonal tapered pin geometry for press-fitting the PCB into the base. The tapered hex shape eases assembly alignment and compensates for my FDM printer undersizing small circular features.

<img src="images/lofted_hexagonal_pcb_pins.png" alt="Lofted Hexagonal PCB Pins" width="500">

**Chamfers for mating alignment** -- Lead-in chamfers on mating surfaces to guide parts together during assembly.

<img src="images/chamfers_for_mating_alignment.png" alt="Chamfers for Mating Alignment" width="500">

**Press fit tolerance for bearings** -- Bore dimensioned with an interference fit to securely retain the 608 bearings without adhesive.

<img src="images/press_fit_tolerance_bearings.png" alt="Press Fit Tolerance for Bearings" width="500">

## Similar Projects

- [Filament Scale by Thingiverse user](https://www.thingiverse.com/thing:4099380)
- [Filament Holder with Scale (Thingiverse)](https://www.thingiverse.com/thing:6298761/files)
- [Filament Spool Holder with Integrated Load Cell (Printables)](https://www.printables.com/model/918699-filament-spool-holder-with-integrated-load-cell)
